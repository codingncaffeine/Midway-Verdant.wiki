# Midway Verdant

**Midway Verdant** is a low-level, clean-room emulator of the original Xbox, written in C++23. The console's own boot ROM, flash image and kernel run unmodified on an emulated machine: the MCPX southbridge, the NV2A graphics processor, the audio processor with its DSPs, IDE storage, the SMBus devices and the legacy PC devices behind the LPC bridge. There is no high-level emulation of the kernel or of any library: the firmware talks to emulated registers and the emulator answers as the hardware does.

The goal is to play the console's games at full speed with the firmware running as it does on the console. The guest CPU runs under hardware virtualisation (KVM on Linux) at host speed, with the console's time kept from the work it does, while every device around it is emulated on a timeline of console cycles. Our own Pentium III interpreter and recompiler are kept as the reference: the KVM core is checked against them, and they make runs that repeat exactly for testing. The machine runs retail game discs as a libretro core (offered as an optional Xbox core by [Emutastic for Linux](https://github.com/codingncaffeine/Emutastic-For-Linux)) and in a standalone SDL3 window. See [[Architecture]] and [[Status]].

Repository: <https://github.com/codingncaffeine/Midway-Verdant> (GPL-3.0).

## Why this wiki exists

Two reasons:

1. **A developer record.** Writing a device from public documents and then watching a real firmware accept or reject it produces facts that no single document contains: which bit the kernel polls, which answer it wants, what order things happen in. This wiki keeps those facts next to the sources they came from, so the reasoning behind each register and timing can be re-checked.
2. **A workflow others can copy.** The project is clean room: no leaked material, no copied emulator code, and a mechanical scan that refuses proprietary files. The method (a ladder of allowed sources, a provenance ledger, a pre-commit scan with positive controls) is described in [[Clean-Room Methodology]] and [[Clean-Room Receipts]] in a form that does not depend on this console.

## What you need

Midway Verdant contains none of the console maker's code or data and ships none. You supply dumps from your own console:

- the 512-byte MCPX boot ROM,
- a flash image (256 KiB, 512 KiB or 1 MiB),
- nothing else: the hard disk (blank, retail layout) is created on the first start; a raw image of your own can be used instead (a qcow2 one has to be converted to raw first),
- and the EEPROM is generated from the running kernel's own key on the first start, then kept (see [[SMBus SMC and EEPROM]]).

**To play:** [[Installing and Playing]] walks through the release core in RetroArch, from the download to a game with a working controller.

Game discs are read from XISO or full-dump images. A host with `/dev/kvm` is required to play; the reference interpreter (`--cpu p6`) runs anywhere but is not play speed. Building needs a C++23 compiler, CMake, Ninja and SDL3; the Vulkan renderer loads the Vulkan loader at run time and the tests that need a device skip when there is none.

## Start here

| Page | What it covers |
|---|---|
| [[Status]] | What runs today and what is next. |
| [[Architecture]] | The machine on one bus and one timeline, the two CPU backends, the threads, the embeddable core boundary (the libretro core and the SDL3 shell), the renderer and shell choices, the repository layout. |
| [[Clean-Room Methodology]] | The policy, the source ladder, the receipts discipline, the mechanical guards, what it costs. |
| [[Clean-Room Receipts]] | The provenance ledger: one row per load-bearing hardware fact with its source tier and how it was confirmed. |

## Hardware

| Page | What it covers |
|---|---|
| [[MCPX Legacy Devices]] | The 8259 pair and ELCR, the 8254 timer (1.125 MHz input), the MC146818 clock, the ACPI power-management block, the POST port, ISA odds and ends. |
| [[PCI and Memory Map]] | Configuration mechanism #1, every function and its BARs and interrupt lines, the physical map, open-bus behaviour. |
| [[Flash and Boot ROM]] | The mirrored flash window, the 512-byte boot ROM overlay, the hide bit, and how both are modelled under the fast mode. |
| [[SMBus SMC and EEPROM]] | The SMBus controller, the system management controller, the EEPROM and how a valid image is generated with the kernel's own key. |
| [[IDE and Storage]] | The ATA disk with its security lock, raw images and the blank retail drive, the ATAPI DVD drive and the game disc images it reads, transfer timing. |
| [[NV2A GPU]] | Registers, the pushbuffer walker and the FIFO thread, the Kelvin state machine, the shader translators, textures, the 2D engine, the live Vulkan renderer, the capture format. |
| [[APU and DSP56300]] | The live audio processing unit, voice synthesis, the idle-voice protocol, our DSP56300 decoder, core (with a compiled execution path) and DMA engine, and what the firmware's audio program does. |
| [[ACI AC97]] | The AC'97 controller: bus-master channels, descriptor lists consumed at 48 kHz, and the interrupt rules the kernel depends on. |
| [[USB and Network]] | The OpenHCI controllers, the front-panel hub, the gamepad with rumble, and the network controller with no cable. |
| [[CPU and Fast Mode]] | The backend interface, the KVM backend and the guest clock, and our reference interpreter with its KVM oracle. |

## Deep dives

| Page | What it covers |
|---|---|
| [[Boot Process]] | What the firmware does on this machine, step by step, and how each step was observed. |
| [[Debugging and Tooling]] | The runner, trace categories, milestones, capture and replay tools, the per-frame cost log and profiler, the libretro host, the gate and push flow, the scans, tooling gotchas. |
