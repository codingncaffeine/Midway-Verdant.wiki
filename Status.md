# Status

This page is the short version of where the project stands. Anything not listed under "What runs today" is either partial (see "Partial or open") or does not exist yet.

## What runs today

- **The firmware boots under the fast mode and the kernel finishes its start-up.** The boot ROM interprets its initialisation script, hides itself, decrypts the second-stage loader into RAM and jumps to it; the loader answers the SMC's challenge, decompresses the kernel and starts it. The kernel initialises the interrupt controllers, timer and clock, scans PCI, probes memory, validates the EEPROM, unlocks the hard disk, initialises the DVD drive, the audio blocks and the GPU, then goes on to start a disc or the dashboard. A front-panel reset restarts the machine (a warm reboot). See [[Boot Process]].
- **The boot animation plays, with sound.** The live GPU renders the animation's whole stream, including its closing logo, through the Vulkan renderer; the animation's audio is synthesised by the voice processor and the two DSP56300 cores and reaches the AC'97 controller. The animation's pace and jingle timing are checked by an automated smoke test, also under host load. See [[NV2A GPU]], [[APU and DSP56300]] and [[ACI AC97]].
- **Retail game discs load and play.** The DVD drive reads XISO images and full dumps (the game partition at its offset), reports the disc authenticated and answers the structure and mode commands. Retail titles run their intro movies (decoded by the game and drawn, or through the video overlay), menus and gameplay, many at their full frame rate; compatibility is partial and uneven (see below). See [[IDE and Storage]].
- **The renderer is wired into the live machine.** The GPU resolves DMA objects from instance memory, feeds every Kelvin method to the state machine as the pushbuffer is consumed, and renders on the host's Vulkan device. It covers the vertex-program and fixed-function transform pipelines (skinning, lights, texgen, fog), the register combiners and the texture-shader modes (pass-through, clip plane, bump environment, dependent reads, the dot-product family), polygon offset, anti-aliased surfaces, clears with channel masks, the 2D classes (surfaces, image blit), the video overlay (YUV 4:2:2) and the RAMDAC colour table. Render targets stay on the GPU and are sampled in place; the pusher runs on a FIFO thread by default; new shaders and pipelines are compiled on worker threads (a draw that needs one is skipped until it is ready, instead of stalling the frame); clamp-to-border textures show their border colour; textures get the anisotropic filtering they ask for, or more by option.
- **Audio is synthesised and played.** The voice processor decodes PCM (8, 16, 24 and 32-bit) and Xbox ADPCM buffers and stream segments, with pitch, the amplitude envelope, the low-pass filter, eight sends and multipass (submix) voices. The GP and EP run their frames on their own thread; the AC'97 controller reads the encode processor's output ring at the sample clock. The DSP56300 core has a compiled execution path. An optional direct mix plays every voice straight to stereo at its loudest send, without the DSPs' effects.
- **Controllers work.** Two OHCI host controllers, the front-panel hub and the gamepad behind it, four ports with rumble. Any SDL3 gamepad or the keyboard drives pad 1 in the window; a libretro frontend's RetroPads map onto the four ports.
- **Two ways to run it.** `midway-verdant` is the SDL3 shell: a window showing the scanout (`--window`, with `--gpu` for live rendering) or a headless runner with the instruments described in [[Debugging and Tooling]]. `midway_verdant_libretro` is a libretro core: one console frame per `retro_run`, video from the scanout with the overlay, audio from the AC'97 output, rumble back to the frontend, a blank retail hard drive created on demand and compiled shaders cached between runs.
- **A reference CPU core.** `--cpu p6` runs our own IA-32 Pentium III interpreter and recompiler with a P6 timing model, checked against KVM instruction by instruction; its runs repeat exactly, which makes it the reference for testing. It is not play speed. See [[CPU and Fast Mode]].
- **The network controller is brought up with no cable.** Titles with network code reset the engines and read the PHY; the link reads as down. No frames are sent or received.
- **The test suite and gates.** About two hundred unit tests cover the clock and scheduler, bus and PCI, the legacy devices, SMBus and EEPROM, crypto, the pushbuffer walker, the Kelvin state machine, both shader translators, the texture decoder and 2D engine, the Vulkan renderer (skipped without a device), the DSP decoder, core and DMA engine, the APU, the AC'97 controller, USB, the network controller, the guest clock, the P6 core and the RetroPad mapping. Boot and audio/video smoke tests check milestone bands, pace and sound when firmware dumps are present. See [[Debugging and Tooling]].

## Performance

- **The guest clock.** In the fast mode the console's time is the work its virtual CPU did (the vCPU thread's CPU time, scaled), not the host's wall clock; long exits (the GPU's pusher, a paused frame, a descheduled thread) cost the console nothing. The pace test passes pinned to two busy cores.
- **The kernel's idle loop halts.** The kernel never executes HLT; its two idle loops are found by shape and a hardware breakpoint turns an empty turn of either into a halt, so guest time skips to the next event.
- **The FIFO thread.** The pusher runs on a thread of its own by default; the CPU reads a progress value from DMA_GET instead of waiting for the whole queue.
- **Selective write tracking.** Only the pages under textures and render targets are watched (KVM's manual dirty log), so the guest keeps large pages everywhere else.
- **The renderer.** Three frames in flight, uploads and write-backs recorded into the frame's command buffer, batched write-backs, uniform and descriptor reuse, vertex data packed per attribute, render targets sampled on the GPU, and persistent shader and pipeline caches.
- **Audio.** The processors run beside the CPU on their own thread; the DSP core runs a compiled path; programs polling a peripheral bit that cannot change yet skip those polls exactly.
- **DVD reads** run on a reader thread of the image's own, read ahead, with the page cache warmed at idle priority.

## Partial or open

- Compatibility is not complete. Titles differ in how far they get; some stall at a start-up wait, some render with visible faults (a texture-shader or combiner case not yet matched, a depth or colour buffer reaching memory in a different order than on the console), and the audio of some titles is not yet exact.
- The renderer is judged by pictures and by replaying captures; a scored comparison against hardware reference images is not done.
- The standalone window does not play audio; the libretro core is the audio path.
- The DSP timing uses the manual's basic rule, not its timing appendix.
- The reference CPU core is not play speed; the KVM core is the way to play.
- The guest's time-stamp counter can run ahead of console time by a fraction of a second over a long run, because it follows wall time through short exits that leave the CPU.
- BRDF texture mode (it reads zero), occlusion queries (a visibility report says every pixel passed) and point sprites are not implemented.

## What does not exist yet

- A hypervisor backend for Windows (the interpreter is the only CPU backend there).
- Internal resolution scaling, save states, memory units, the headset, HD modes and widescreen.
- Network traffic.

## Next

- Compatibility fixes driven by pushbuffer captures, traces and the instruments listed in [[Debugging and Tooling]].
- Internal resolution scaling and HD modes (480p, 720p, widescreen) as core options.
- Windows and macOS builds of the core.
- DSP timing from the manual's timing appendix.
