# Clean-Room Methodology

Midway Verdant's central promise is that it contains no Microsoft code or data and was written without access to any. Every device, down to individual register bits and bus timings, was derived from public technical documentation and from observing what the console's own firmware does when it runs on the emulated machine, then implemented independently. This page describes what that discipline means in practice, the source ladder that enforces it, how it is checked mechanically, and what it costs.

The project is a low-level emulator: the console's own boot ROM, flash image and kernel run unmodified on emulated hardware, so the firmware is both the thing being emulated against and the most direct source of ground truth. That makes the policy sharper than usual. The firmware is *observed* (what does this register read as when the machine runs?) but never *consulted* (nothing about how it was written is used), and none of its contents appear anywhere in the repository or on this wiki.

## What "Clean Room" Means Here

A traditional clean-room reimplementation splits the work between two isolated teams: one writes a functional specification from documentation and black-box observation, the other implements against that specification having never seen the original's source. This project enforces the same separation by discipline rather than by organisational isolation:

- The specification step and the implementation step are kept distinct. Hardware notes are written first, each listing the public sources it came from; code is written from the notes.
- Only facts about *behaviour* cross the boundary: what a register reads back as, which bus cycle follows which, what a program does at the hardware boundary. Never source code, never a disassembly pasted into the tree, never a data structure copied from a leak.
- The only references consulted are public documentation, public community reverse-engineering, and the firmware's behaviour on the emulated machine. Other emulators are read, at most, to answer a narrow behavioural question (see tier 4).
- Anyone who has read leaked Microsoft source, development-kit material or internal documents does not contribute to the project. Nothing of that kind is present in the working tree, and no note is derived from it.

## The Source Ladder

In order of how directly a fact may be used:

1. **Observation.** The console's own firmware (boot ROM, flash image, kernel) running on the emulated machine, and the traces and captures taken of what it does: bus accesses, PCI configuration writes, register polls, command streams. The firmware is supplied by whoever runs the emulator, comes from their own console, and is never committed, packaged or redistributed. It is studied the way an engineer without a datasheet studies an unfamiliar chip: by what it does, not by how it was built. This is the strongest source, because the firmware either works on the model or it does not.
2. **Doc.** Public specifications and datasheets: the Intel 8259A, 8254 and Motorola MC146818 datasheets, the ACPI specification, PCI Local Bus 2.2, ATA/ATAPI, AC'97, OHCI, the NXP DSP56300 Family Manual, the public datasheets of the SMBus parts, the Intel IA-32 manuals and public instruction-timing tables, and the envytools / nouveau documentation of the NV20 family's registers, FIFO and DMA objects, plus the NV_register_combiners and NV_vertex_program OpenGL extension texts.
3. **Community RE.** Published community reverse-engineering: the xboxdevwiki (read through the Wayback Machine), Andrew "bunnie" Huang's paper AIM-2002-008 on the console's security architecture, Michael Steil's published work on the hidden boot code, the Xbox-Linux project's documents, a board-level factory debug guide (a repair document, not source code), and the open-source homebrew toolchain nxdk with its pbkit headers (MIT) and its pgraph tests.
4. **Behavioural, read not copied.** Open-source emulators (xemu, Cxbx-Reloaded, QEMU and others) may be read to understand *behaviour*, as any engineer reads prior art, when tiers 1 to 3 leave a narrow question open: what does this field mean, in what order does the hardware do these two things. No code is copied, transliterated or structurally mirrored. They are GPL-2 and this project is GPL-3, which would not permit it even if the clean-room rule did not already forbid it. One public-domain source, abaire's nv2a_vsh_cpu vertex-program decoder, is read for behaviour in the same way, as a second opinion on the instruction layout.

Each fact in the [[Clean-Room Receipts]] ledger names the tier it came from, and rows from tier 4 name the project whose behaviour was read.

### What is not a source

- **Leaked Microsoft source** of the kernel, the development kit or anything else.
- **The official development kit (XDK)**: its headers, libraries, samples and documentation.
- **Internal Microsoft documents**, and any note derived from any of the above.

None of these is consulted, and the working tree contains none. Where a fact would be a quick lookup in such material, the project measures instead (see "What it costs" below).

## The Receipts Discipline

Every non-obvious hardware fact is tied to a checkable observation instead of an assumption. The facts are collected, with source tier and method of confirmation, in the [[Clean-Room Receipts]] ledger: one auditable table so the clean-room claim can be checked at a glance rather than reconstructed from a dozen subsystem pages. In practice:

- **Provenance per block.** Every hardware block has a note listing the public sources it was written from and what the traces confirmed. Code is written from the note. The note is where a later reader finds out why a bit is set the way it is.
- **Confirmed means observed.** A fact is only called confirmed when a trace, a timing band or a named test shows it. Facts known only from a public page stay marked as documented and not yet confirmed by trace, and are never upgraded by assumption.
- **Registers confirmed by the firmware's own access pattern.** For example, the 8254 timer's input clock is not taken from a page that says "slightly off a PC's": the kernel's one-millisecond divisor, observed on the bus, fixes it at 1.125 MHz.
- **Model wrong, firmware right.** When the firmware does something the model does not expect, the default assumption is that the model is wrong. That held every time: a blank EEPROM left the kernel idling, a single interrupt bit was not what the audio wait wanted (the handler needs a derived summary bit), a vertex program that collapsed every vertex to one point turned out to read the viewport through constant slots the model never filled. The ledger collects these because they are the most informative rows.
- **Instruments that cannot lie.** Timing checks are bands (a floor and a ceiling), not point values. A control that plants the fault must fail. Observation code must not change the state it observes. See [[Debugging and Tooling]].

## Mechanical Guards

Policy is backed by a scan that runs before every commit and again over the whole tree before every push.

**The pre-commit scan** (`tools/precommit-scan.sh`) refuses to let the following reach the public repository:

- **By file pattern:** names and extensions that carry console dumps and game data (`.bin`, `.rom`, `.iso`, `.xiso`, `.xbe`, `.qcow2`, `.img`, `.raw`, `.cso`), and anything staged from the local-only folders for notes, reference material, scratch work and snapshots.
- **By magic bytes:** an Xbox executable header at the start of a file, and the media-signature string that marks a game disc image, anywhere inside a file.
- **By size:** a binary file whose size is exactly that of a boot ROM or a flash image (512 bytes, 256 KiB, 512 KiB, 1 MiB) is treated as a dump until proven otherwise.
- **By known hash:** the MD5 of the boot ROM and the flash images the project was developed against.
- **By content:** personal patterns (kept in an untracked file so the patterns themselves never reach the repository) and conversational phrasing in comments.

The scan proves its own patterns before trusting them: each personal pattern must match its own planted sample, or the scan refuses to run rather than report clean. A second script (`tests/tools/scan-controls.sh`) plants each kind of forbidden file in a scratch folder (a 512-byte file, a 1 MiB blob, a file with the executable magic, a file with the disc signature, a chatty comment, a 256-byte EEPROM-sized blob) and requires the scan to refuse every one of them while passing a clean source file. That control runs in CI as well as in the local gate. A scan that cannot see the fault is worse than no scan.

**The identity audit** (`tools/identity-audit.sh`) checks that every author and committer in the history, local and remote, is the project identity, so no personal address ends up in the public history.

## Why It Matters

1. **License hygiene.** Nothing proprietary and nothing that could contaminate the GPL-3 licensing. The only Microsoft material involved is the firmware dumps, which the person running the emulator supplies from their own console and which are never distributed. The emulator never needs a Microsoft key: the guest code carries and uses its own, and where the emulator must produce data the kernel authenticates (the EEPROM), it reads the kernel's key out of the running kernel in guest RAM instead of embedding it (see [[SMBus SMC and EEPROM]]).
2. **It is a stronger result than a port.** A real boot ROM, real flash image and real kernel that boot, unlock their disk, initialise their GPU and audio blocks and submit their own boot animation to a model written from public documents means every layer had to be independently correct for that to work. A model that merely resembles the documentation would not get that far.
3. **It produces documentation as a by-product.** Because every fact has to be re-derived and written down to be trusted, the project ends with an accurate record of how the hardware and firmware interact at the boundary. This wiki is largely that record, organised for reading.
4. **Others can copy the workflow.** The ladder, the ledger and the scan are independent of this console. A project that wants the same claim can adopt them as they are.

## What It Costs

In some corners the quick answer would sit in material the project does not use. The policy accepts the slower path:

- **Audio voice-processor details** beyond what the public wiki and the DSP manual give. The firmware's own audio program is observed running instead, and what it does at its boundary is measured (see [[APU and DSP56300]]).
- **Some NV2A method semantics.** The envytools chapter on the 3D class is unfinished, so field meanings come from the nxdk headers, from the OpenGL extension specifications, and from two public vertex-program decoders that agree on the layout; the renderer is judged against the firmware's own captured command streams and, later, against hardware reference images from the pgraph tests (see [[NV2A GPU]]).
- **Management-controller quirks.** The SMC's behaviour is taken from the community documentation and the factory debug guide, and from what the firmware reads and writes; values that cannot be confirmed that way stay marked as documented and not yet confirmed.
- **Timing ground truth.** Hardware timing that no public document gives can only be settled against a real console. Until then timing is modelled from the public numbers and bounded by bands, and the ledger says which rows are still unconfirmed.

The same path the better-known emulator for this console took is followed here: slower in places, with every line defensible.

## How It Was Maintained

Each block was worked in small independently testable steps, with its hardware note written before the code. A step was not considered done until a headless trace or a named test showed the specific behaviour it targeted. A machine that is wedged or half-working can still produce a plausible log, so "it looks right" was never accepted; the milestone bands in the boot smoke test and the named unit tests are the record. Every batch of commits went through the build with warnings as errors, the content scan, the full test suite run twice on two pinned CPUs, and CI on Linux and Windows before it landed on the main branch (see [[Debugging and Tooling]]).

## Worked Examples

Three short cases show the ladder in use. Each has a full row in [[Clean-Room Receipts]].

### The timer clock

- A public page says the console's timer clock is "about six per cent off a PC's". A PC's 8254 input is 1.193182 MHz.
- Reading that as a ratio gives 1.125 MHz, but a ratio read from prose is a guess (tier 3).
- The kernel's trace settled it: it programs channel 0 in mode 2 with a reload of 1125 to get one millisecond (tier 1).
- The band test then checks the result end to end: timer interrupts injected over a two-second run must land between 950 and 1050 per second.

### The viewport

- The first renders of the boot animation collapsed every vertex to a single point.
- The vertex program reads two constants that no method in the captured stream ever loads.
- The public XF-context table in the envytools register database (tier 2) says the hardware keeps the fixed-function transform state, including the viewport scale and offset, inside the vertex constant file itself.
- Implementing that aliasing made the geometry land on its target, and the interpreter test that places the animation's geometry on its render target keeps it that way.

### The audio program

- The kernel stopped making progress on a flag of its own, and probes that raised single interrupt bits did nothing.
- The first model was the missing piece, not the firmware: the interrupt handler ignores any interrupt without a derived summary bit (behaviour read from a reference emulator, tier 4, and confirmed by the kernel's handler), and the real wait was a voice handshake reported through a front-end trap.
- The DSP core was written from the NXP manual (tier 2), its opcode table generated from the manual's own encoding tables. Running the firmware's audio program offline showed it loaded none of its DMA pointers: the decoder had the register form of MOVEP reversed, and the manual's encoding page settled it.
- The program's instructions are never reproduced here or in the repository: only the behaviour at the boundary is recorded.

## Unconfirmed Is a Legitimate State

The ledger is deliberately honest about what is only documented:

- A fact known from a public page but never seen in a trace is listed as "documented; not yet confirmed by trace" and keeps that label until a trace, a band or a test earns it a better one.
- Where two public sources disagree (for example the numbering of the shadow-compare functions), both are recorded, the choice made is stated, and the row stays open.
- Where the model is a placeholder that answers a poll so the firmware can proceed, the page for that block says so, and the ledger does not count the placeholder as a confirmed behaviour.

## Adopting the Workflow

Nothing here is specific to one console. A project that wants the same defensibility needs four things:

1. A written ladder of allowed sources, with the explicit "not a source" list, agreed before the first line of device code.
2. A provenance note per hardware block, updated as the block lands, listing sources and what the traces confirmed.
3. A ledger that holds provenance only (fact, tier, how confirmed, where explained), with the explanation living on the subsystem pages and a one-line footer linking back, so nothing is written twice.
4. A scan that refuses proprietary files mechanically, that proves its own patterns, and that has positive controls in CI.

The rest follows: when the firmware disagrees with the model, fix the model, and write down which fact changed.
