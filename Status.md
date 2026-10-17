# Status

This page is the short version of where the project stands. Anything not listed under "What runs today" does not exist yet.

## What runs today

- **The firmware boots under the fast mode.** With a boot ROM and a flash image supplied, the guest CPU (a KVM virtual machine presented as a Pentium III Coppermine) runs the boot ROM, which interprets its initialisation script, hides itself, decrypts the second-stage loader into RAM and jumps to it. The loader answers the SMC's challenge, decompresses the kernel and starts it. All of this takes about ten milliseconds of guest time. See [[Boot Process]].
- **The kernel's hardware initialisation completes.** It initialises the interrupt controllers, timer and clock, scans PCI, probes memory size, reads and validates the EEPROM, unlocks the hard disk with the password it derives, initialises the DVD drive, the audio blocks and the GPU, and submits its boot animation to the GPU. The interrupt controllers, timer, clock, SMBus, EEPROM, IDE and the legacy ports are modelled; the APU and the AC'97 controller are live devices; the USB and network blocks are placeholders. See [[MCPX Legacy Devices]], [[SMBus SMC and EEPROM]] and [[IDE and Storage]].
- **The boot animation's GPU stream is captured and rendered offline.** The pushbuffer walker consumes the stream the kernel writes (about 159 thousand methods over fourteen frames in a captured run). `--capture` records it; `mv-pbcap` replays it through the Kelvin state machine, the vertex-program and register-combiner translators and the texture decoder, and renders it through the Vulkan backend to PNG files. What renders today are the six dim environment faces of the animation's first moments; the later, visible draws use the fixed-function transform mode the renderer does not implement yet. See [[NV2A GPU]].
- **The APU is a live device.** Our DSP56300 runs the firmware's audio program every 1500 Hz frame in the running machine: three DMA lists per frame, one 32-sample stereo frame to output FIFO 0. A voice setup engine decodes the voice methods, advances voices through their buffers and raises the front-end trap the kernel waits on. See [[APU and DSP56300]].
- **The AC'97 controller is a live device.** Its PCM out channel walks the kernel's descriptor list at 48 kHz on the timeline and interrupts on completion; samples go to a sink. See [[ACI AC97]].
- **The kernel passes its boot-animation audio wait.** Its GPU stream grows from about 159 thousand methods over 14 frames to about 285 thousand over 25.
- **The test suite and gates.** About eighty unit tests cover the clock and scheduler, bus and PCI, the legacy devices, SMBus and EEPROM, crypto primitives, the pushbuffer walker, the Kelvin state machine, both shader translators, the texture decoder, the Vulkan renderer (skipped without a device), the DSP decoder, core and DMA engine, the APU registers, GP and voice engine, and the AC'97 controller. A boot smoke test checks the milestone bands when firmware dumps are present. See [[Debugging and Tooling]].

## What does not exist yet

- Nothing is displayed in a window: the only pictures are PNG files written by the offline tools.
- The GPU in the live machine is a register store with the pushbuffer walker, notifier and semaphore execution; the renderer is not wired into the running machine.
- The animation's visible draws use the fixed-function transform mode, which the renderer does not implement, so the frame buffer still renders black; the kernel then waits in a swap throttle (two frames outstanding).
- No samples are synthesised (the mix buffer is silent) and there is no sound output.
- The cycle-counted CPU core is not started. Only the KVM fast mode exists. See [[CPU and Fast Mode]].
- USB controllers, the network controller and the audio codec interface are placeholders that expose their PCI identity and registers only. There are no controllers, no network, no sound output.
- The DVD drive has no media: every read answers "medium not present". No game disc is read.

## Next

- The fixed-function transform in the renderer, and the swap throttle the kernel waits in.
- The live GPU wired to the Vulkan renderer, and the scanout surface shown in a window.
- Sound output from the AC'97 sink.
- DSP timing from the manual's timing appendix, then the encode processor and sample synthesis in the voice processor.
- The cycle-counted CPU core, checked against the fast mode by differential traces.
- Controllers (the USB host controllers and the gamepad device), then discs.
