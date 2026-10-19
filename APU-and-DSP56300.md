# APU and DSP56300

The audio processing unit (APU, PCI 0:5.0) is the MCPX's audio engine. It is built around three blocks: a fixed-function **voice processor** (VP) that mixes voices into buses, and two programmable **DSPs** of the Motorola/NXP DSP56300 family, a **global processor** (GP) that post-processes the mixed buses and an **encode processor** (EP) that encodes them for the output. Audio leaves through FIFOs into the AC'97 codec interface (ACI, PCI 0:6.0). The firmware uploads its own DSP programs; they have to run for the boot animation to advance, which is why this page is largely about the DSP.

The APU is a live device in the running machine: register window, scatter-gather spaces, FIFO rings, a 1500 Hz frame clock driving the voice processor, the GP and the EP, and a voice setup engine that takes the kernel's and the titles' voice methods and reports back to the driver the way the hardware does. The voice processor synthesises; the GP and EP run their programs on the DSP56300 core (decoder, core, DMA engine, processor wrapper) on a thread of their own.

## Structure (from the public documentation)

| Block | Role |
|---|---|
| VP | 256 voices (64 of them 3D-capable) feeding 32 mix bins |
| MIXBUF | 32 bins of 32 samples each; the GP reads and writes it as DSP memory |
| GP | DSP56300-family core, 24-bit words, memories X, Y and P; reads the mix bins, writes 6-channel frames through FIFOs |
| EP | The same core architecture; encodes the GP's output and feeds the ACI FIFOs |
| Timing | 48 kHz, 24-bit, 32-sample frames, so **1500 frames per second**, a frame every 0.6 ms |

The DSP clock is documented as about 160 MHz, which gives roughly 106,666 core cycles per frame. This is not yet confirmed.

The GP and EP together produce the stereo stream the ACI plays ([[ACI AC97]]): the GP writes frames of the mixed buses, and the EP encodes eight GP frames at a time into 256 stereo samples for its FIFO 0, the ring the AC'97 controller plays.

## The live device

The APU is a live device on the bus: one 512 KiB window (BAR0, PCI 0:5.0, IRQ 5) with the global registers, the voice processor's method window, and the two processors' blocks. Register names follow the public register listing; behaviour is what the traces showed.

| Offset | Register or block | Behaviour |
|---|---|---|
| +0x1000 | Interrupt status | Write one to clear; bit 0 is a derived summary (below) |
| +0x1004 | Interrupt enable | The kernel writes 0, then a mask, later the mask with bit 0 added |
| +0x1100 | Front-end control (FECTL) | Method mode in bits 7:5, trap reason in bits 11:8 |
| +0x1300, +0x1304 | Front-end decoded method and parameter | Filled when the front end traps |
| +0x1500, +0x1504 | Front-end force bits | Bit 15 of the second is "setup engine idle voice": trap to the host |
| +0x2000 | Setup engine control | Written 0 .. 0xF |
| +0x202C | Voice structure base | Where the 0x80-byte voice structures live in RAM |
| +0x2040, +0x2044 | GP scratch / FIFO scatter-gather table addresses | |
| +0x20D4, +0x20D8 | Highest valid entry index of each table | The kernel's FIFO table has two pages, so index 1 |
| +0x2054, +0x2060, +0x206C | List heads: 2D, 3D, multipass | 0xFFFF is empty |
| +0x3024.. | Output FIFO 0-3 ring registers (base, end, current) | |
| +0x3064.. | Input FIFO 0-1 ring registers | |
| +0x20000 | Voice processor method window | Free-entry count at +0x10 answers 0x80; the kernel polls it before each method |
| +0x30000 | GP block | X at +0, MIXBUF at +0x5000 (X:$1400), Y at +0x6000, P at +0xA000, reset word at +0xFFFC |
| +0x50000 | EP block | Same layout; the EP is held in reset during the boot animation |

**Reset words.** Bits 0 and 1 both set mean run. The kernel writes 0, then 1, then 3: held in reset, block on with the DSP held, then released. Releasing bootstraps the program from scratch (see below). Clearing either bit holds it again.

**Scratch and FIFO spaces** are the concatenated 4 KiB pages named by the two scatter-gather tables (8-byte entries, physical address first). The table-size registers hold the highest valid entry index, not a count.

**FIFO rings.** Each output or input FIFO has base, end and current registers in RAM space. The kernel's FIFO 0 ring is 8 KiB (base 0, end 0x2000). A current pointer below base starts at base; one at or past end refuses the write (the hardware hangs).

**Frame clock.** Frames run only while the setup engine's count mode (SECTL bits 4:3) is on, starting one period after it is turned on. XGSCNT counts 32 samples a frame and takes the value the host writes. The kernel and the titles stop the count, zero XGSCNT, release the GP and EP and turn the count on, so both processors start on the same frame. At each frame the event walks the voices and fills the GP's MIXBUF with the voices' mix (under the machine lock) and hands the processors' run to the APU thread. The GP is resumed every frame; the EP is resumed every frame too, but its start-of-frame flag rises only when the count is a multiple of eight frames: it then reads the eight frames the GP has just finished from its rings in scratch and writes 256 stereo samples to its FIFO 0.

**The APU thread.** The GP and EP run their frames on a thread of their own, beside the CPU, as the hardware runs them (`MV_APU_THREAD=0` runs them inline). The next frame waits for the previous one. Everything that reads or writes the processors' state from the machine's side waits for the frame in flight too (the register window outside the voice processor's method window, the processor accessors, reset, the statistics, and the AC'97 controller before it reads a buffer the EP may be writing), so what the CPU observes is what it observed when the frame ran inline, while the processors no longer hold the machine lock. The record of RAM pages devices wrote is kept in atomic words because this thread writes RAM too.

**Front-end memory fence.** A write of FEMEMDATA (+0x1334) stores its value at the physical address in FEMEMADDR (+0x1324) at once: the setup engine takes each voice method as it is written, so every method queued before the fence is done. DirectSound sets the fence and waits for the value to appear in RAM.

**Interrupt summary.** Status bit 0 is derived: it is set while another enabled status bit is pending and bit 0 itself is enabled, and the PCI line follows it. The kernel's interrupt handler answers "not mine" unless bit 0 is set. This behaviour was read from the reference emulator (tier 4) and confirmed by the kernel's handler.

Tests: `ApuRegisters.*` and `ApuGp.*`.

## The voice side and the front-end trap

The voice processor's methods are written through the window at +0x20000. The setup engine decodes them into the voice structures in RAM at the base in register 0x202C.

| Method | Offset | Effect |
|---|---|---|
| SET_CURRENT_VOICE | 0x2F8 | Selects the voice structure the following writes address |
| VOICE_LOCK | 0x2FC | Brackets a group of field writes |
| SET_VOICE_CFG_* / TAR_* | 0x300-0x37C | Configuration and target fields |
| SET_VOICE_BUF_BASE / LBO / CBO / EBO | 0x3A0 / 0x3A4 / 0x3D8 / 0x3DC | Buffer base, loop begin, current offset, end offset |
| SET_CURRENT_INBUF_SGE / _OFFSET | | The voice-buffer table entries the kernel fills for a voice's input |
| SET_VOICE_SSL_A / B | | A stream voice's two segment lists |
| SET_ANTECEDENT_VOICE | 0x120 | Handle in bits 15:0, list in 17:16: inherit, 2D top, 3D top, multipass top |
| VOICE_ON | 0x124 | Starts the voice; envelope start states in the top byte |
| VOICE_OFF, VOICE_RELEASE | 0x128, 0x12C | Turn the voice off; start its release |
| VOICE_PAUSE | 0x140 | Action bit 18 pauses or unpauses |

Voice structure fields (public listing): configuration at +0x00..+0x1C, buffer start +0x20, loop sample +0x24, state +0x54 (paused bit 18, new bit 20, active bit 21), current offset +0x58, end offset +0x5C, and +0x7C holding the pitch in bits 31:16 and the next voice handle in bits 15:0 (0xFFFF ends a list). The lists are walked 2D, 3D, multipass, so a submix's sources are all mixed first.

### Synthesis

Each frame every active, unpaused voice renders 32 output samples:

- **Input.** A buffer voice reads PCM (8, 16, 24 or 32-bit) or Xbox ADPCM from RAM through the voice-buffer table; a stream voice plays its segment lists in turn. A voice advances `32 x 2^(pitch/4096)` source samples a frame and interpolates linearly.
- **Envelope.** The amplitude envelope has delay, attack, hold, decay, sustain and release phases, stepped at 1500 Hz.
- **Filter.** The DLS2 low-pass, where the voice's filter mode asks for it.
- **Mix.** The voice mixes into its eight bins with its 1/64 dB volumes and the bins' headroom; the bins reach the GP's MIXBUF as 24-bit words each frame. The GP's mix buffer also answers at X:0xC00-0xFFF, an alias the kernel's boot program uses for its effects output.
- **Multipass voices** (format bit 21) take no samples from memory: their input is the mix bin named in bits 20:16 as the voices walked before them left it this frame, on both channels, emptied once read when CLEAR_MIX (bit 26) is set; they then run envelope, filter and sends like any other voice. DirectSound routes effects sends and group volumes through such submix voices.
- **Loops and one-shots.** A voice with the LOOP format bit (bit 25) wraps from the end offset to the loop begin. Programming the end offset of a looping voice keeps its place. A one-shot buffer that plays to its end turns off. Programming a playing one-shot's end starts it again from its beginning, which is how the kernel replays a sound on a voice it still counts as playing.
- **Release.** A voice released with an amplitude release rate of zero from a running envelope keeps sounding at the level it held until VOICE_OFF (the kernel's boot drones are released this way). A zero-rate release of a voice whose envelope never ran (a DirectSound buffer without an envelope) ends it at once, with the voice retiring on the next frame.

### The idle-voice protocol

Turning a voice off (VOICE_OFF, a one-shot played out, a stream run dry, the end of a release) leaves it on its list, inactive, with its notifier written (status done, in the first segment list's notifier for a buffer voice, the list in play for a stream) and the notify interrupt bits raised. The setup engine then reports the voice idle (SE2FE_IDLE_VOICE) on **every frame it is still listed**, until the host takes it off its list; a report already pending is not raised twice. A report raised while the front end is trapped is **dropped, never queued**: the voice reports again on the next frame it is still listed, so nothing is lost, whereas a queued report could reach the host after its handler had freed the voice. This is how DirectSound learns that a buffer has stopped, and a title that plays a sound and waits for it to finish depends on it.

**The trap.** When the "setup engine idle voice" force bit is set, an idle report traps the front end to the host: FECTL method mode (bits 7:5) becomes "trapped", the trap reason (bits 11:8) is requested, FEDECMETH reads 0x8000, FEDECPARAM holds the voice handle, and status bit 4 is raised. Further reports wait until the host writes FECTL with another mode; the kernel writes halted, then free-running, and the next report is delivered on a later frame.

Tests: `ApuVoices.VoiceOnLinksAtTheTopOfItsListAndTheEngineRetiresItAtTheBufferEndWithATrap`, `ApuVoices.ALoopingVoiceWrapsAndRetiresOnlyWhenTurnedOffAndQueuedTrapsWaitForTheFrontEnd`, `ApuSynthesis.AZeroRateReleaseOfAVoiceWhoseEnvelopeNeverRanEndsItAtOnce` (with `AReleaseRateOfZeroHoldsTheVoiceUntilVoiceOff` as its control), `ApuVoices.AnIdleReportRaisedWhileTheFrontEndIsBusyNeverReachesAHostThatTookTheVoiceOffMeanwhile`, `ApuSynthesis.AMultipassVoiceReadsItsSubmixBinAndClearMixEmptiesIt` and `ApuRegisters.AFrontEndMemoryFenceStoresItsValueAtTheFenceAddress`.

## The DSP56300 core

`src/apu/dsp` holds a DSP56300-family core written from the public NXP DSP56300 Family Manual (chapters 3, 4, 5, 12 and 13). It models the processor as the APU's two processors use it:

- 24-bit words; two 56-bit accumulators A and B; four 24-bit inputs X0, X1, Y0, Y1;
- eight triples of address (R), offset (N) and modifier (M) registers; a 16-deep system stack; the status, operating-mode and loop registers;
- fractional arithmetic with **convergent rounding** and **transfer limiting** (the accumulators saturate when read out through a 24-bit path);
- the address generation unit's linear, modulo, multiple wrap-around and reverse-carry modes;
- hardware DO and DOR loops and REP; jumps, subroutine calls, PC-relative branches, bit tests and bit-test branches; peripheral and control-register moves;
- X, Y and P memories (the GP has 6144, 2048 and 4096 words) with the peripheral space X:$FFFF80-$FFFFFF belonging to the owner, which adds its own registers there.

Instructions outside the implemented set stop the core with their name, so a missing instruction shows as a message, not silent misbehaviour. The set now covers what the console's own programs and the titles' audio programs use, including CMPU, DIV, NORM and NORMF, CLB, EXTRACT, INSERT, MERGE, the multiplies by 2^-n and the su/uu forms, DMAC, LRA, BRKcc, TRAPcc and the cache controls. Condition codes follow the manual's per-instruction tables: for example TST tests the named accumulator, ADD, SUB and CMP with an immediate, ADDL, ADDR, SUBL, SUBR, ADC, SBC, INC and DEC compute the carry, the multiplies, NEG, ABS, RND, CLR and TST leave C alone, TFR changes no condition code, and shifts by a count take C from the last bit shifted out. Cycle counts follow the manual's basic rule of **one cycle per instruction word** until the timing appendix's table is applied.

### Execution paths

Each program word is compiled once into a 64-byte record: its fields packed into 16 slots (a compile-time colouring of the letters that share a pattern, checked by a `static_assert`; a word whose fields would not fit takes the reference path), the extension word and the operation class fetched once, and a handler per parallel-move kind or operation class. The handlers are the same semantic code as the reference path, instantiated per kind (`execute_op<O>`, `parallel_move_kind<M>`), so the per-instruction pattern tests and the big switches fold away. A lean run loop calls the handler and does the step's bookkeeping; REP, tracing, the PC histogram and unpackable words go through `step()`. The full decoded form stays as the **reference path** (`set_reference`). On a snapshot of a title's GP the compiled path takes 4.4-5 ns an instruction against 67 ns for the reference path (and about 12 ns for the cached path it replaced); in a heavy race the GP's time fell from 28.0 to 14.4 s of a run and the time the CPU waited for the processors' thread from 20.9 to 9.7 s.

**Exact skipping of polls.** A program that polls a peripheral bit that cannot change yet skips its polls exactly: the frame flag, and a DMA list still running (its end-of-list flag, $FFFFC5 bit 7, and its control register's running and stopped bits, $FFFFD6 bits 4 and 5, hold until the transfer's end on the core's clock), for the jump form and for the relative-branch form (BRCLR/BRSET). The skip stops short of the end cycle, so the loop sees the bit rise at the same instruction and cycle as when it polls every time (registers, both counters and the exit point match in a test across six end points). One title's GP spent 23 % of its executed cycles in three such loops.

Tests also include `DspCore.TheCompiledPathMatchesTheReferencePathOnRandomInstructionsAndStates` (200,000 random words on random states, whole state compared, with a planted dispatch fault as its control), `.CarryFollowsEachInstructionsRule`, `.AWaitOnAFrameStaticBitSkipsToTheBudgetsEndWithTheSameResult` and `.APollOnARunningDmaSkipsToItsEndWithTheSameResult`.

Tests: `DspCore.ImmediateMovesAndStoresWithPostIncrement`, `.FractionalMultiplyAccumulateAndRounding`, `.LimiterSaturatesAccumulatorReads`, `.HardwareLoopRepeatsAndRestoresState`, `.BranchesAreRelativeToTheInstruction`, `.PeripheralMovesAndBitBranches`, `.ModuloAddressingWraps`, `.UnknownInstructionStopsWithAMessage`.

### Lessons the core taught

- **A loop address names an instruction's last word.** The address operand of DO and DOR is the address of the *last word* of the final instruction in the loop, not its first. A two-word final instruction therefore puts the loop address on its extension word.
- **PC-relative displacements are from the instruction's own address.** A branch to itself is displacement zero.
- **Test encodings by hand carefully.** An immediate short move puts its data in bits 15-8.
- **Damaged manual text is not an instruction.** Three lines of the manual's converted text had been kept as fully fixed encodings with a register name or a digit for a mnemonic, and a fully fixed row outranks the parallel-move decoder; the words of an MPYR and an MPY with parallel moves therefore stopped a processor as unimplemented. They now decode through the parallel-move tables. A duplicate, nameless copy of the short-immediate SUB row had the same effect.

## The decoder, generated from the manual

The opcode table is not typed in: it is **generated from the manual's own encoding pages**.

1. The manual is converted to text with the layout preserved.
2. A script scans chapter 13 and keeps every line whose trailing tokens are 24 single characters, each `0`, `1` or a field letter. Each such line is a mnemonic, an operand form and a 24-bit pattern. The extraction yields 190 encodings, written to a generated header.
3. A few rows come out wrong from the text conversion, and each is corrected by hand after checking against its neighbours:
   - the long form of the conditional branch is printed with the short form's pattern; the long form follows BScc, BSR and BRA with a different fixed prefix;
   - the register-to-memory MOVE(C) prints a letter O where bit 7 is a fixed 0; the same slip occurs in BCHG and BTST with an effective address;
   - the short-immediate form of SUB is lost from the text: it follows ADD and CMP with the immediate-size field set to a particular value;
   - three single-register rows (DEC, INC, REP) print a stray field letter in their bit pattern;
   - two spurious rows picked up from running text are dropped.
4. The decoder matches a word against the table with the most fixed bits first. Anything that does not match is a **parallel-move instruction**: bits 23-8 are a data-bus move (ten formats), bits 7-0 a Data ALU operation, decoded from the manual's tables 12-13 to 12-20.

Test: `DspDecode.KnownWordsFromTheManual` decodes words the manual prints; `DspDecode.EveryWordOfTheKernelsGpProgramDecodes` decodes every word of the firmware's audio program from a capture.

## The DMA engine

The processors move audio through a DMA engine driven by lists of **command blocks** in the DSP's memory, copying between DSP memory and a buffer in the APU's scratch space or one of the processor's FIFOs, with sample format conversion on the way.

### Command blocks

Seven words per block, at a 14-bit address in DSP memory:

| Word | Content |
|---|---|
| 0 | Next block address, with an end-of-list flag in bit 14 |
| 1 | Control: interleave (bit 0), direction (bit 1, to the buffer), write back the scratch offset (bit 4), buffer id (bits 5-8), sample format (bits 10-12), interleave step (bits 14-23) |
| 2 | Count: a sample count, or for interleaved transfers channels - 1 in the low four bits and the per-channel block count above |
| 3 | Offset in DSP memory |
| 4 | Offset in the scratch buffer |
| 5 | Scratch buffer base |
| 6 | Scratch buffer size minus one |

The DMA's view of DSP memory is X at 0, Y at 0x1800, P at 0x2800.

### Buffers

| Id | Buffer |
|---|---|
| 0-3 | Output FIFOs 0-3 (to the buffer) |
| 0-1 | Input FIFOs 0-1 (from the buffer) |
| 0xE | Circular scratch buffer: wraps at base + size and writes the offset back when asked |
| 0xF | Plain scratch buffer |

### Sample formats

| Id | Format | Notes |
|---|---|---|
| 0 | 8-bit | Rounded to 8 bits with the sign bit flipped (unsigned bytes), saturated |
| 1 | 16-bit | Little-endian |
| 2 | 24-bit, MSB-justified in 32 bits | |
| 3 | 32-bit | Two DSP words per sample |
| 6 | 24-bit, LSB-justified in 32 bits | |

A format outside this list makes the hardware skip the transfer; the model does the same and records it.

### Registers and timing

The processor exposes four DMA registers: next block, start block, control and configuration. A control write of 1 starts the list, 2 stops, 3 freezes, 4 unfreezes, 5 aborts; the status carries running, stopped and frozen bits. The list's data moves at START, but the engine reports **running** (and holds its end-of-list condition) until the **transfer time** has passed on the core's clock: one cycle per byte moved, and at least 16 cycles even for an empty list. This is the first timing model, not a measured one.

**Lists are walked over time.** A list need not end: one title's GP list reaches a block whose next word is sample data that names the same block again. The engine therefore covers a stretch of the list at once (64 KiB or 256 blocks), stays running for the transfer time at a byte a cycle, and walks on from where it stopped once the processor has run that long, so an endless list keeps moving data while the processor runs on until it is stopped, aborted or reset. Holding a processor's reset also resets its DMA engine (registers cleared, nothing pending); the processor memories keep what the host loads into them.

Tests: `DspDma.ScratchToXMemoryIn24BitLsbFormatAndBack`, `DspDma.CircularScratchWrapsAndWritesTheOffsetBack`.

## The processor wrapper

`Processor` combines a core, a DMA engine and the peripheral registers the console adds in the DSP's I/O space:

| Address | Register |
|---|---|
| X:$FFFFC4 | Halt: bit 0 stops the core until the next frame |
| X:$FFFFC5 | Interrupt status: bit 1 start of frame, bit 7 DMA end of list; a write clears the written bits |
| X:$FFFFD4-$FFFFD7 | DMA registers (next block, start block, control, configuration) |

**Reset and release.** Held in reset the core is stopped. On release the processor does the boot ROM's work: it loads program memory from the first 0x800 words of scratch (each a 32-bit word with the DSP word in its low 24 bits) and starts at P:0.

**A frame.** `run_frame` raises start-of-frame, clears the halt and runs the core until it halts itself or the cycle budget is spent, returning the cycles used. `MV_DEBUG_DSP_PCHIST=gp,ep` counts the cycles spent at each program address.

## What running the firmware's audio program showed

Run offline against captured RAM, and then live against the device above, the observable behaviour at the boundary is:

- Reset release bootstraps program memory from scratch and the core starts; every word decodes.
- **Frame 0 clears its memories and halts.** Every later frame runs three DMA lists: 31 scratch-to-X reads of 128 bytes, 14 X-to-scratch writes of 128 bytes, then one 128-byte block (interleaved, 2 channels of 32, 16-bit) to output FIFO 0. That last block is one 32-sample stereo frame at 48 kHz, the AC'97 rate (see [[ACI AC97]]).
- That is 46 transfers and 5,888 bytes per frame, using 16,000 to 18,000 cycles of the 106,666-cycle budget.
- Each DMA request is: STOP, FREEZE, write the next-block pointer, UNFREEZE, START, wait for the running bit, wait for end-of-list, clear it. An engine that finished instantly could never be seen running, so the engine stays busy for at least 16 cycles.
- **The register form of MOVEP writes the peripheral when W is set**, as the immediate form does (manual page 13-135). The decoder had the direction reversed, so the program never loaded its DMA pointers and only the first list ever ran. The model was wrong and the firmware right. Test: `DspCore.RegisterFormPeripheralMovesWriteWithWSetAndReadWithWClear`.

`DspDma.TheKernelsGpProgramRunsFramesAgainstTheCapturedMemory` now expects three output frames and 138 transfers over four frames. Only these behaviours are recorded: the program's instructions, its listing and where in the firmware it lives are not reproduced here or in the repository.

## The kernel's audio handshake

The boot animation's audio wait was first mistaken for a missing interrupt bit. Probes that raised single status bits were treated as spurious, because the kernel's handler ignores any interrupt without summary bit 0. The real wait is a voice handshake, observed at the hardware boundary:

1. The kernel configures a looping 32-sample voice (unity pitch, 16-bit mono, loop, no persist) at the top of the 2D list and turns it on.
2. Some time later it turns the voice off, and waits on a flag of its own until the hardware reports that voice idle through the front-end trap.
3. Its handler for a trapped method 0x8000 clears the flag, and the kernel resumes the front end.

With the setup engine the trap fires on the next frame after the voice-off. The kernel then restarts its audio engine and starts more voices (12 on and 11 retired in ten seconds), and the GPU stream grows from about 159 thousand methods over 14 frames to about 285 thousand over 25. The earlier reading, that the GP's own DMA clears the wait, is superseded.

The same handshake is what titles' sound libraries rely on, and the details matter: a library that turns a voice off once per hardware voice of a buffer and waits on a flag its idle-report handler clears hangs after its intro if the engine reports a turned-off voice only once and an APU frame fell between two of those writes. Reporting every frame the voice is still listed (see the idle-voice protocol above) removed that stall. Further handshakes: the memory fence (above), and the one-shot voice that turns off at its end so a buffer's completion is seen.

## Open items

- **DSP timing** from the manual's timing appendix, replacing the one-cycle-per-word rule.
- **Exactness of effects.** The GP's effects and the titles' mixes are not verified against recordings of hardware beyond the boot sound (whose loudness envelope correlates 0.88 with a recording of a real console, with the same dominant 16-sample period, and whose spectral peaks match) and byte-exact output for an open-source SDK's audio sample. 3D positioning and the full filter set are not verified.
- **Speed.** The processors' thread can still pace audio-heavy titles; the CPU waits for it at each frame (the wait is counted in the libretro unload report).
- Documented, not yet confirmed by trace: the 160 MHz clock, the mix-buffer alias at X:0xC00 (inferred from the program), and the meaning of several GP block control words near the top of its block.

Provenance for each fact above: see [[Clean-Room Receipts]].
