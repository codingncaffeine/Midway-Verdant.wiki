# USB and Network

The MCPX has two OpenHCI USB host controllers (PCI 0:2.0 on IRQ 1 and 0:3.0 on IRQ 9) and an Ethernet controller (PCI 0:4.0 on IRQ 4). The USB side is a working device chain that carries the gamepads; the network controller is brought up with no cable plugged in. This page documents both as implemented.

## OHCI host controllers

Each controller is written from the OpenHCI 1.0a specification (its register file, the HCCA, endpoint and transfer descriptors, the root hub). Every millisecond while operational it starts a frame: the frame number is written into the HCCA, the interrupt endpoints of the frame's periodic list run, then the control and bulk lists; finished transfer descriptors go onto the done queue, written back to the HCCA as their delay interrupt asks. Isochronous endpoints are skipped (nothing on the console uses them). Transactions run whole within a frame, not bit-timed. Each controller has four root-hub ports. The reset line returns the registers to their hardware-reset values and re-detects the ports.

- **Error retirement.** A transfer descriptor retired with an error posts the done queue at once, whatever its interrupt delay: the driver's status descriptor sits behind the halted endpoint descriptor and its interrupt would never come, so the driver timed out and reset the port.
- **Short replies.** A device whose IN reply is shorter than the requested length and fills its last packet exactly ends the data stage with a zero-length packet instead of a stall.
- **Level-triggered line.** On the console IRQ 1 is the first USB controller, a level-sensitive PCI interrupt, not a keyboard. The kernel sets its ELCR bit; the PC rule that keeps IRQ 1 on edge mode would drop that bit. With the line on edge mode, a status bit set between the driver's read of its interrupt status and the write that clears it kept the line high without a new edge, the interrupt was lost for good and no transfer completed again. Only the timer and the cascade stay edge-triggered (see [[MCPX Legacy Devices]]).

## The devices

- **The front-panel hub.** A 1.0 to 1.5 board has a four-port hub on root port 1 of the first controller (the front-panel board). The kernel flags these boards (LPC bridge revision at or below 0xB3) so that games look for controllers behind it: front ports 1 to 4 sit on its ports 3, 4, 1 and 2. A pad on a root port is disabled by the kernel, so the pads hang off this hub.
- **The pad.** A compound device: an internal three-port hub with the gamepad function (the XID class) on its port 1; ports 2 and 3 are the memory-unit slots, empty here. Descriptors and the 20-byte input report follow the community documentation of the Controller S. The report carries the digital buttons, the eight analog buttons (0-255) and the two sticks; the host maps its own controller onto it from any thread.
- **Rumble** comes back as an output report and goes to the host gamepad (SDL3 in the window, the frontend's rumble interface in the libretro core).
- **Host mapping.** In the window, the first SDL3 gamepad or the keyboard drives the pad on front port 1. In the libretro core, four RetroPads map onto the four ports (a unit test presses every RetroPad control alone and checks that it moves exactly its Xbox control's byte or bit). `--press BUTTON@FROM-TO` holds a button on pad 1 from the command line.

Instruments: `--trace usb` logs per-transfer-descriptor and register lines and the done-queue write-back; the libretro core's unload report gives each pad's poll, report and class-request counts. Tests: `usb_test.cpp` and `retropad_test.cpp`.

## Network controller

The MCPX's Ethernet controller exists, with no cable. The network stack linked into titles with system link or online play brings the controller up at start-up: it resets the transmitter and receiver and waits for their status, reads the PHY's registers through the management interface and asks for the link state. A missing device answers every register with all ones, so a management transfer never reported itself finished and every interrupt cause read as pending. The model instead:

- completes each management transfer in the access that starts it;
- presents a PHY at address 1 with auto-negotiation enabled and the link down (other addresses float high), with the IEEE 802.3 clause 22 registers;
- makes the interrupt status and the MII status write-one-to-clear and drives IRQ 4 through the mask;
- reports both engines stopped when they are stopped.

Frames are never sent or received. Register layout is taken from the public driver names for this family and from an open-source emulator's model, read for behaviour.

## Open items

- Network traffic: no frames are sent or received.
- Memory units and the headset (the pad's other two hub ports) are not modelled.
- Isochronous transfers are skipped.

Provenance for each fact above: see [[Clean-Room Receipts]].
