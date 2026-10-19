# MCPX Legacy Devices

The MCPX southbridge carries the whole PC-AT legacy core behind its LPC bridge: a cascaded pair of 8259A interrupt controllers, an 8254 interval timer, an MC146818-compatible clock with CMOS, an ACPI power-management block, the POST code port and a handful of ISA odds and ends. The console's kernel programs all of them exactly as a PC operating system would, which makes them the first devices the firmware touches after the boot chain and the easiest to check against public datasheets. This page documents each device as the emulator implements it, and which parts the firmware's own traffic has confirmed.

None of these devices is aware of the CPU backend. They sit on the bus and the master timeline (see [[Architecture]]); their timing is derived from the timeline by exact ratio.

## I/O map

| Ports | Device | Notes |
|---|---|---|
| 0x00-0x0F | 8237 DMA controller 1 | Registers stored and read back; no transfers (nothing on the console uses ISA DMA). |
| 0x20-0x21 | Master 8259A | Cascade input on IRQ2. |
| 0x40-0x43 | 8254 timer | Channels 0-2 and the control word. |
| 0x4D0-0x4D1 | ELCR | Edge/level control for the master and slave. |
| 0x61 | NMI status / timer 2 gate | Gate, speaker data, refresh toggle, timer 2 output. |
| 0x70-0x73 | MC146818 RTC and CMOS | Index at 0x70, data at 0x71. |
| 0x80-0x8F | POST code port and DMA page registers | Port 0x80 records codes with timestamps. |
| 0x92 | System control port A | A20 bit only. |
| 0xA0-0xA1 | Slave 8259A | Output drives master IRQ2. |
| 0xC0-0xDF | 8237 DMA controller 2 | Stored, no transfers. |
| 0xF0-0xF1 | Coprocessor error | Accepted and ignored. |
| LPC BAR0 (0x8000 on a retail console) | ACPI power-management block, 256 bytes | The block follows BAR0 wherever software puts it. See below. |

Every port that no device claims reads as all ones and is counted and logged. The kernel probes the Super I/O ports (0x2E and 0x2F) that only development kits populate; the model leaves them unclaimed, so they read as all ones.

## Interrupt lines

The following lines are wired in the machine. All reach the 8259 pair as edge or level inputs; the kernel's ELCR programming decides which.

| IRQ | Source | Modelled as |
|---|---|---|
| 0 | 8254 channel 0 output | Edge, an event on the timeline. |
| 1 | USB host controller 0 | Level from the OpenHCI controller (see [[USB and Network]]). |
| 3 | NV2A | Level from PMC (see [[NV2A GPU]]). |
| 4 | Network controller | Level from the controller's interrupt status through its mask (see [[USB and Network]]). |
| 5 | Audio processing unit | Level following the summary bit of the status/enable pair (see [[APU and DSP56300]]). |
| 6 | AC'97 controller | Level from the channel conditions (see [[ACI AC97]]). |
| 8 | RTC | Level; register C's read clears it. |
| 9 | USB host controller 1 | Level from the second OpenHCI controller (no device is attached to it). |
| 11 | SMBus controller | Level from the control/status pair (see [[SMBus SMC and EEPROM]]). |
| 14 | IDE primary channel | Level (see [[IDE and Storage]]). |

The numbers are the interrupt-line values the model writes into each function's configuration space, taken from the public function dumps (see [[PCI and Memory Map]]).

## 8259A pair and ELCR

Two 8259A controllers: master on 0x20/0x21, slave on 0xA0/0xA1, slave output wired to master IRQ2. Line 2 is the cascade and cannot be raised from outside.

### What is implemented

- **Initialisation words.** ICW1 (edge or level, single or cascade, ICW4 needed), ICW2 (vector base), ICW3 (cascade wiring), ICW4 (8086 mode, automatic EOI). The vector base of each unit is the one the kernel writes; the pair never assumes the PC's 0x08/0x70.
- **Operation words.** OCW1 is the interrupt mask. OCW2 has non-specific and specific EOI, rotate on non-specific and specific EOI, set priority, and rotate in automatic EOI mode (the last tracked loosely). OCW3 selects reading IRR or ISR and poll.
- **Priority.** Fully nested mode with rotation: line `(i + priority_add) & 7` has priority `i`. Special fully nested mode is honoured on the cascade.
- **Output.** The pair presents a level to the CPU backend. `pending_vector` tells the backend which vector would be delivered without acknowledging it; `acknowledge` performs the INTA cycle: sets ISR, clears IRR in edge mode, returns the vector. A request that is withdrawn before acknowledgement yields the spurious vector (IRQ7's).
- **Cascade.** An acknowledge on IRQ2 reads the slave's pending line and returns the slave's vector, then re-evaluates whether the slave still drives the cascade. The slave's INT output follows its state after every change, so an EOI or a mask write that uncovers a request raises the cascade again.
- **Wake-up.** When the output becomes asserted the backend is kicked, so a CPU sleeping in HLT or about to enter the guest sees it promptly (see [[CPU and Fast Mode]]).

### ELCR

Port 0x4D0 (master) and 0x4D1 (slave) are the edge/level control registers. Only the timer (IRQ 0) and the cascade (IRQ 2) are fixed to edge mode, so the master's writes are masked to 0xFA. The PC rule that also keeps IRQ 1, 8 and 13 on edge does not hold here: IRQ 1 is the first USB controller, a level-sensitive PCI interrupt, and a level line held on edge mode loses every request that arrives while it is already high. A line marked level in the ELCR is held in IRR for as long as the source asserts it; a line marked edge latches only on a rising edge.

### What the firmware confirmed

- The kernel initialises both units with edge triggering, cascade and an ICW4 selecting 8086 mode without automatic EOI.
- It writes both ELCR registers; the slave is written to mark two of its lines (IRQ 11 and 12) as level, (IRQ 11 is the SMBus controller's line).
- The timer interrupt arrives through this path at 1 kHz: the boot smoke test injects it over a two-second run and requires 950 to 1050 interrupts per second.

Open: the slave's vector base is the one the kernel writes; the boot-time log was not annotated with it, so it is documented here as "whatever the kernel programs".

## 8254 programmable interval timer

Ports 0x40, 0x41, 0x42 (channels 0, 1, 2) and 0x43 (control word).

### Clock

The input clock is **1.125 MHz**. The public wiki describes the console's timer clock as "about six per cent off a PC's"; a PC's 8254 runs at 1.193182 MHz, which is 6.06 per cent above 1.125 MHz. The value is confirmed by the kernel itself: it programs channel 0 in mode 2 with a reload of 1125 to obtain one millisecond. The clock is held as an exact ratio of the master timeline, so a count is derived from elapsed cycles when it is read; nothing is ticked.

### Channels

- **Channel 0** output is IRQ0. The edge is an event on the timeline, scheduled from the programmed mode and reload, not polled. In the fast mode the vCPU and the timeline are not in lockstep, so an edge can arrive while the previous one is still latched and the 8259 would merge them; a late edge goes to a backlog (bounded at 200) and is raised again at each acknowledge, and a new channel 0 rate voids it (the accurate mode keeps the hardware's behaviour). The run summary reports late ticks delivered and dropped.
- **Channel 1** exists and counts but has no wired output (historically DRAM refresh).
- **Channel 2** is gated by port 0x61 bit 0; its output reads back on port 0x61 bit 5. A gate rising edge reloads the channel in modes 2 and 3.

### Modes and access

| Mode | Behaviour as implemented |
|---|---|
| 0 | Interrupt on terminal count: output high after the count expires; IRQ edge once. |
| 1 | Hardware-triggered one-shot: output low while the count runs, high after the terminal count. |
| 5 | Hardware-triggered strobe: output high, low for one clock at the terminal count. |
| 2, 6 | Rate generator: output low for the last clock of each period; IRQ edge once per period. |
| 3, 7 | Square wave: count decrements by two per clock; output high for the first half of the period. |
| 4 | Software-triggered strobe: output high, low for one clock at the terminal count; no IRQ edge. |

- Access modes: LSB only, MSB only, LSB then MSB. Writing the LSB of a two-byte count stops the count until the MSB arrives.
- A new count takes effect on the next clock: the load time is one input clock after the write.
- A reload of 0 means 65536.
- Counter latch commands and the **read-back command** (latch count and/or status of the selected channels) are implemented; status bytes carry the output state, null-count flag, access mode, mode and BCD flag.
- BCD counting is stored but not implemented (the firmware never uses it).

### Tests

`Pit.ModeTwoPeriodProducesIrqEdgesOnTheTimeline` and `Pit.ModeThreeSquareWaveAndModeZeroOneShot` check the period and the output waveform against the datasheet. The boot smoke test checks the injected interrupt rate end to end.

## MC146818 real-time clock and CMOS

Ports 0x70 (index; bit 7 is the NMI mask and reads back set) and 0x71 (data), with 128 bytes of CMOS.

### Time

The time registers (seconds, minutes, hours, weekday, day, month, year, with alarms) advance with the master timeline from a base fixed at reset. The base is the host's clock or, for a deterministic run, `--rtc-time UNIX`. Civil-from-days arithmetic is done in the emulator, so no host time zone is involved. The century lives in CMOS byte 0x7F, not at 0x32 where PC firmware keeps it: the kernel's clock read takes the time registers 0x00-0x09 and then index 0x7F. Writes to the time registers while register B's SET bit is clear re-base the clock; writing B with SET going from 1 to 0 applies the registers.

Register B selects BCD or binary and 12 or 24 hour format; conversion is done on every read and write, so whichever format the kernel selects is what it sees.

### Registers

| Register | Behaviour |
|---|---|
| A (0x0A) | Divider and rate select. Reset value selects the 32.768 kHz divider and a 1024 Hz periodic rate. Bit 7 (UIP) is set for the last 244 microseconds of every second, as the datasheet specifies. |
| B (0x0B) | SET, PIE, AIE, UIE, binary, 24-hour. Reset value is 24-hour binary. |
| C (0x0C) | Interrupt flags; reading returns and clears them and drops IRQ8. |
| D (0x0D) | Valid-RAM-and-time bit, set ("battery good"). |

The periodic interrupt rate is `32768 >> (rate - 1)` Hz for rates 1 to 15, scheduled on the timeline; the update-ended interrupt fires at second boundaries; alarm interrupts are implemented. IRQ8 is a level driven by the enabled flags.

### What the firmware confirmed

The kernel programs register A with a divider and rate value and register B with 24-hour BCD and all interrupt enables off, then reads the clock through the index/data pair. Test `Rtc.TimeRegistersFollowTheTimelineAndPeriodicInterruptsFire` covers the time advance and the periodic interrupt.

## ACPI power-management block

The LPC bridge's BAR0 points at a 256-byte I/O block: PM1 status/enable/control, a 24-bit PM timer, and the MCPX's own registers in the same range.

| Offset | Register | Behaviour |
|---|---|---|
| +0x00 | PM1 status | Write one to clear. |
| +0x02 | PM1 enable | Stored. |
| +0x04 | PM1 control | SLP_EN (bit 13) with SLP_TYP (bits 12:10) requests a power transition; the bit is self-clearing and the machine requests power off with the type in the report. |
| +0x08 | PM timer | 32-bit counter at **3.375 MHz**, derived from the timeline. |
| +0x20 and up, +0xC0 and up | MCPX general-purpose and SMI registers | Stored and logged until understood. |

The kernel writes the general-purpose event enables at +0x22 and +0x28, toggles a byte at +0xCF between two values repeatedly (a GPIO; what it drives is not known), and writes a few bytes at +0x49, +0xCD, +0xD9 and +0x26. The model stores them; their meaning is documented as unconfirmed.

The rate and width are what the kernel's performance counter assumes: its frequency query returns 3375000, and its counter read takes the timer port as a 32-bit value and carries on bit 31 into its high word. A counter at the PC's 3.579545 MHz that wrapped at 24 bits ran 6 % fast and fell back to zero every 4.7 s, so a deadline computed near the top of the range was never reached and anything paced by the counter (movie players, timed menus) saw time run backwards. The SCI/SMI routing of the PM1 and general-purpose events is not implemented.

## POST port and ISA odds and ends

- **Port 0x80** is the boot chain's classic progress instrument. Every write is recorded with its timeline stamp. The firmware this project was developed against writes nothing to it, so the boot milestones come from RAM markers and device events instead (see [[Boot Process]]). Reading returns the last code.
- **Port 0x61**: bit 0 is the timer 2 gate, bit 1 the speaker data, bit 4 toggles every ~15 microseconds (the DRAM refresh toggle that software spins on as a crude delay), bit 5 reads timer 2's output.
- **Port 0x92**: bit 1 is A20. The fast-reset bit is not acted on.
- **8237 DMA** registers are stored and read back. The console does not use ISA DMA.

## Open items

- The meaning of the MCPX-specific PM registers: documented, not yet confirmed by trace.
- BCD mode on the PIT, and SCI/SMI delivery from the PM block, are not implemented because the firmware does not use them.
- The slave PIC's vector base and the exact IRQ numbers are as the kernel and the public function dumps give them.

Provenance for each fact above: see [[Clean-Room Receipts]].
