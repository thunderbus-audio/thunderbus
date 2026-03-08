# ThunderBus — Design Specification

---

# 0. System Overview

An open-hardware modular audio mixer built around a digital TDM backplane.
Designed for the builder first, shareable with the world.

## What it is

A mixing console in modular form:

- **I/O modules** are channel strips — each carries its own codec and analog front-end. All modules use fixed 8-TDM-slot framing on their TDM lane. Modules with fewer channels occupy only their assigned TDM slots within the frame.
- **The Brain** is the mix bus — it receives digital audio from inputs, routes, intermixes, applies basic EQ and a master limiter, and feeds output modules.
- **The DSP module** is outboard effects — an optional send/return card for heavy processing (reverb, compression, convolution, etc.). Deferred to v2 — combined I/O modules already free enough TDM lanes, but DSP is priority #3.

All audio moves between modules as digital TDM over a passive backplane. Analog stays local to each module — no analog signals cross board boundaries.

## Priority

1. **Modular mixer** — Brain + I/O modules on a passive backplane. This is the core product.
2. **Monitoring / visualization** — the wow factor. Must not constrain the core design.
3. **DSP module** — optional add-on for effects send/return. Power-user extra. Deferred to v2.

## Block Diagram

```
                          +------------------+
                          |    POWER BOARD    |
                          |  USB 5V / PD 15V |
                          |  5V dig + 12V ana |
                          +--------+---------+
                                   |
                    +--------------+--------------+
                    |         BACKPLANE            |
                    |  (passive: TDM, ctrl, power) |
                    +--+-------+-------+-------+--+
                       |       |       |       |
                    +--+--+ +--+--+ +--+--+ +--+--+
                    |SLOT | |SLOT | |SLOT | |SLOT |
                    |  0  | |  1  | |  2  | |  3  |
                    +--+--+ +--+--+ +--+--+ +--+--+
                       |       |       |       |
                    module  module  module  module
                   (input) (output) (future) (future)

                          +------------------+
                          |   BRAIN MODULE   |
                          |  (daughterboard  |
                          |   on backplane)  |
                          +------------------+

                          +------------------+
                          |  CONTROL BOARD   |
                          |   (UI, presets,  |
                          |    monitoring)   |
                          +------------------+
                                   |
                          UARTs + TDM snoop
                                   |
                              (backplane)
```

---

# 1. Brain Module

The Brain is always present. It is the system's clock master, bus controller, and audio mixer.

## Platform

STM32H7 (H743 or H753). Dev board already in hand.

## Responsibilities

- **Clock master** — a dedicated 24.576 MHz crystal oscillator (on a small daughter board for prototype swappability) generates MCLK. This is a real audio-frequency oscillator, not the STM32's internal PLL. SAI1 derives BCLK and LRCLK; SAI2 runs in synchronous mode sharing SAI1's clocks. All module codecs slave to Brain clocks.
- **Control bus master** — discovers modules at boot, configures them, controls gain, queries status via a multidrop serial control bus (see Section 2).
- **Audio mixer** — receives input streams via DMA, routes and intermixes them, applies basic biquad EQ and a master limiter, sends result to output modules.
- **Telemetry source** — computes RMS, peak, and basic FFT data internally (v1). Sends pre-computed meter data to the Control Board over UART.

## What the Brain does NOT do

Heavy DSP. No reverb, no multiband compression, no convolution. If you want that, plug in a DSP module (v2). The Brain handles routing, level, basic EQ, and the master limiter — the mixer fundamentals.

## Firmware Requirements

- Brain firmware enables the independent watchdog (IWDG), kicked in every audio block callback. If the processing loop stalls, the system resets within 50 ms and restores last persisted parameters.

## SAI Allocation (v1)

The STM32H7 has 2 SAI blocks x 2 sub-blocks = 4 independent TDM streams.

| Peripheral | Mode   | Stream                        |
|------------|--------|-------------------------------|
| SAI1A      | RX or TX | Assigned to any module at boot |
| SAI1B      | RX or TX | Assigned to any module at boot |
| SAI2A      | RX or TX | Assigned to any module at boot |
| SAI2B      | RX or TX | Assigned to any module at boot |

v1 has 4 SAI sub-blocks = 4 TDM lanes. All share a single BCLK/LRCLK pair — SAI1 is the clock master, SAI2 runs in synchronous mode slaving to SAI1's clocks.

| SAI sub-block | TDM lane |
|---------------|----------|
| SAI1A         | Lane 0   |
| SAI1B         | Lane 1   |
| SAI2A         | Lane 2   |
| SAI2B         | Lane 3   |

Outside this section, the spec uses platform-neutral **TDM lane** terminology. "SAI" is STM32-specific — the backplane and modules don't care what peripheral generates the clocks and data.

A module may use **1 lane** (input-only or output-only) or **2 lanes** (combined I/O — one RX + one TX). The Brain assigns lanes at boot based on each module's reported capabilities.

**Lane math examples:**

| Configuration                              | Lanes used | Module slots | Spare lanes |
|--------------------------------------------|------------|-------|-------------|
| 1 combined I/O (4-in + balanced out)       | 2          | 1     | 2 (DSP-ready) |
| 1 combined I/O + 1 input-only              | 3          | 2     | 1           |
| 2 combined I/O modules                     | 4          | 2     | 0           |
| 2 input-only + 2 output-only (separate)    | 4          | 4     | 0           |

Combined I/O modules are the most lane-efficient topology — same channel count in fewer slots, freeing lanes for future DSP send/return.

All 8 TDM data lines per direction are routed to all slots on the backplane. v1 Zeus Brain (2 SAI × 2 sub-blocks) uses lanes [0:3]; lanes [4:7] are connector- and backplane-present but unassigned. The Brain assigns active lanes and modules enable their tristate buffers accordingly.

## TDM Framing

All lanes use fixed 8-TDM-slot frames (8 TDM slots × 32 bits = 256 bits per frame). Modules with fewer channels occupy only their assigned TDM slots within the frame. This means one SAI configuration path in firmware — no I2S vs. TDM mode distinction, no variable frame sizes.

**Why TDM everywhere:** Even a stereo module uses 2-TDM-slot framing, not I2S. One framing mode for the entire bus eliminates a branch in firmware and guarantees any module works on any lane without reconfiguration.

## SAI Growth — System-Wide TDM (v2)

v1 assigns 1–2 SAI lanes per module slot (depending on module type), all running fixed 8-TDM-slot framing. System-wide TDM (multiple modules in different slots sharing a single SAI lane by occupying different TDM slot ranges) is a **v2 bus protocol redesign** — it changes the contract between Brain and modules and may require backplane wiring changes. Within a single module, multiple codecs may share a TDM lane using TDM slot offsets — this is internal to the module, not a bus-level concern.

## Audio Processing

All TDM transfers are DMA-driven. The CPU processes audio in block callbacks.

- Block size: 16–64 samples (configurable)
- Processing: gain, routing matrix, biquad EQ (per-channel), master summing, master limiter
- Format: 24-bit audio in 32-bit TDM slots (left-justified, 8 LSBs zero), 96 kHz

## Latency

Target: **< 10 ms** analog-in to analog-out. Not a hard ceiling — this is a "keep it simple, no heavy DSP on the Brain" guideline. Rough estimate at 32-sample blocks:

| Component                    | Estimate          |
|------------------------------|-------------------|
| ADC group delay              | ~0.4 ms           |
| DMA input buffer (double)   | ~0.33 ms          |
| Brain DSP (within callback) | < 1 block (~0.33 ms) |
| DMA output buffer (double)  | ~0.33 ms          |
| DAC group delay              | ~0.4 ms           |
| **Total**                    | **~1.8 ms**       |

To be measured on first prototype.

## Sample Rate

Locked to **96 kHz**. No negotiation. BCLK = 96,000 × 8 TDM slots × 32 bits = **24.576 MHz** — a standard audio frequency. Modules report supported sample rates at boot; any module that does not support 96 kHz is skipped (same gating as the power rail check). The sample rate field remains in the protocol for forward compatibility, but v1 runs one rate.

**Why 96 kHz locked:** A fixed sample rate eliminates boot-time negotiation and simplifies firmware — one BCLK frequency, one DMA configuration, no runtime switching. 96 kHz lands on 24.576 MHz BCLK, a standard audio frequency with clean PLL ratios for every codec worth using.

24.576 MHz BCLK is within reach of short backplane traces at v1 scale. Unpopulated termination resistor footprints on the backplane provide a BOM-level fix if signal integrity needs tuning.

---

# 2. Backplane

The backplane is **passive** — connectors, traces, power distribution. No active components.

The Brain mounts as a daughterboard on the backplane, removable for development. I/O modules plug into backplane slots. The Control Board plugs into the backplane via its own connector — the backplane routes UARTs between the Brain and Control Board connectors, and provides the Control Board with direct access to TDM data and clock lines for passive audio snooping.

All board-to-board connections use **shrouded box headers, 2.54mm pitch**. The backplane carries the shrouded male headers (vertical, through-hole); mating boards (Brain, I/O modules, Control Board) carry female sockets. The shroud provides keying and alignment. No latching mechanism — mechanical retention is handled by front panel screws to the chassis. Each interface sizes its connector to its own pin count (I/O module slots are the largest — exact size TBD after pin map; smaller for Brain and Control Board).

## Slot Pitch & Module Front Panel

Slot pitch is driven by front panel width. The reference front panel fits **2 XLR connectors side by side** (~55–60 mm). This sets the approximate slot-to-slot pitch at **5–6 cm**. Modules can be taller than they are wide — an 8-channel balanced output module would stack 4 rows of 2 XLRs vertically on a single-slot-width front panel. Exact dimensions to be finalized during mechanical design.

## Slot Signals

Each module slot provides:

| Signal              | Direction        | Purpose                                              |
|---------------------|------------------|------------------------------------------------------|
| BCLK                | Brain -> Module  | TDM bit clock (24.576 MHz)                           |
| LRCLK               | Brain -> Module  | TDM frame sync (96 kHz)                              |
| SD_TO_BRAIN[0:7]    | Module -> Brain  | Serial audio data toward Brain (8 TDM RX lanes; v1 Zeus uses [0:3] only — 2 SAI × 2 sub-blocks) |
| SD_FROM_BRAIN[0:7]  | Brain -> Module  | Serial audio data from Brain (8 TDM TX lanes; v1 Zeus uses [0:3] only) |
| CTRL_TX             | Brain -> Module  | Control bus (shared, Brain broadcasts to all)        |
| CTRL_RX             | Module -> Brain  | Control bus (shared, modules respond via tristate)   |
| MIDI_IN              | Module -> Brain  | MIDI data toward Brain (active on Orpheus modules, active-high idle) |
| MIDI_OUT             | Brain -> Module  | MIDI data from Brain (active on Orpheus modules, active-high idle) |
| ADDR[1:0]           | Backplane -> Mod | Slot position (hardwired per slot, sets address)     |
| /DETECT             | Module -> Brain  | Module present (passive short to GND on module)      |
| /READY              | Module -> Brain  | Module MCU booted and ready (driven low by MCU)      |
| /RESET              | Brain -> Module  | Hard reset module MCU (active low, pull-up on backplane) |
| 12V                 | Power            | Analog supply (optional — modules may ignore)        |
| 5V                  | Power            | Digital supply                                       |
| GND                 | Power            | Ground (multiple pins, see grounding notes)          |
| Reserved x2+        | —                | Future use (/IRQ, expansion)                         |

### Notes on slot wiring

**Data routing:** All 8 TDM TX data lines and all 8 TDM RX data lines are fanned out from the Brain to **every slot** on the backplane. The backplane is passive — just traces, no switching. Each module carries tristate buffers (e.g., 74LVC1G125) on its data lines, all high-Z by default. During boot, the Brain assigns each module a specific TDM lane via the control bus. The module enables the buffer on its assigned lane only. This allows any module type in any slot — the Brain is the arbiter and prevents lane conflicts. v1 Zeus Brain (2 SAI blocks × 2 sub-blocks = 4 lanes) uses [0:3] only; lanes [4:7] are wired on the backplane but unassigned — reserved for a future Brain with more SAI peripherals or an FPGA. Wiring 2× the v1 lane count costs cents in connector pins and traces; changing it later costs a backplane respin.

**Buffer default state:** All tristate buffer enable pins (/OE) must have pull resistors ensuring high-Z output at power-on, before the module MCU boots. For active-low /OE (e.g., 74LVC1G125), this means a pull-up to VCC. Without this, a floating /OE during power-up could enable a buffer and cause bus contention.

**Why tristate:** Unused lanes terminate at high-impedance buffer inputs on each module, effectively invisible at TDM data frequencies. No bus contention.

**Series resistors:** Each module places a **33 ohm series resistor** between its tristate buffer output and the backplane connector on every driven line (audio data + CTRL_RX). This limits contention current if two buffers are accidentally enabled simultaneously (firmware bug, MCU glitch during boot), and damps reflections on the fan-out traces.

**Pin layout:** Signal pins should be interleaved with GND pins on the connector for return-path integrity. Each clock and data pin should have an adjacent ground pin.

**MIDI lines:** MIDI_IN and MIDI_OUT are active only on control bridge (Orpheus) modules. Other modules leave these pins unconnected. The backplane routes them to every slot; the Brain ignores MIDI lines from slots that didn't identify as control bridges during boot.

**Reserved pins:** /IRQ (module signals Brain for attention, replaces polling) is reserved for future use. Not wired in v1 — polling works fine with a small number of modules.

## Clock Distribution

Brain's on-board 24.576 MHz crystal oscillator generates MCLK. **MCLK is not distributed on the backplane.** Module codecs derive their internal master clock from BCLK via their internal PLL — a trivial 1:1 ratio lock since BCLK = MCLK = 24.576 MHz. Keeping MCLK off the backplane eliminates a high-frequency trace and simplifies routing — any codec with BCLK PLL works without an external oscillator.

**One BCLK/LRCLK pair** is routed on the backplane, fanned out to all slots. All TDM data lanes share this single clock domain. A single clock domain means SAI2 runs synchronous to SAI1 — no phase alignment issues, no second clock pair on the connector, and two fewer signals per slot.

**Codec constraint:** All module codecs must support BCLK PLL clock recovery (no external MCLK required) at 24.576 MHz, TDM framing with configurable TDM slot offset, and operation within 8-TDM-slot frames at 96 kHz — even if the codec itself uses fewer TDM slots. A 2-channel codec occupies its assigned TDM slots and ignores the rest.

## Control Bus

Module control uses a **multidrop serial bus** inspired by MIDI/DMX framing. This replaces the I2C bus from v0.1.

- Brain is bus master (transmits commands, receives responses)
- **CTRL_TX:** One wire from Brain, fanned out to all slots. Brain broadcasts, all modules listen. Only the addressed module acts.
- **CTRL_RX:** One shared wire back to Brain. Each module has a tristate buffer on its UART TX — high-Z by default, enabled only while responding to a poll addressed to it. Brain's poll-response protocol ensures one talker at a time.
- Addressing is slot-based (ADDR[1:0] pins determine each module's bus address)
- The module MCU still uses I2C or SPI locally to talk to its own codec — that's internal to the module, not on the backplane

### Frame Format

Text-based, human-readable, newline-terminated. Designed to be readable on a logic analyzer or any terminal emulator.

- **Baud rate:** 921600 — 8× headroom over 115200 for future poll rate growth, still 13× slower than BCLK. Every candidate MCU supports it.
- **Frame:** `<ADDR> <CMD> [ARGS...]\n`
  - ADDR: 2-char hex slot address (`00`–`03`), `FF` = broadcast
  - CMD: 4–6 character human-readable command
  - ARGS: space-delimited, command-specific
  - Optional CRC suffix (format TBD)
- **Response:** Same format, from the addressed module
- **Broadcast (`FF`) commands are fire-and-forget** — modules must not respond. This prevents CTRL_RX collisions. For discovery, Brain polls each slot individually.

**Example exchange:**

```
00 PING             → Brain polls slot 0
00 PONG IO 4 2      → Slot 0 responds: I/O module, 4ch in, 2ch out

01 PING             → Brain polls slot 1
01 PONG INPUT 2     → Slot 1 responds: input module, 2 channels

01 GAIN L 0.75      → Brain sets slot 1 left gain to 0.75
01 OK               → Slot 1 acknowledges

FF MUTE ON          → Brain broadcasts mute to all — no response expected
FF DISABLE          → Brain broadcasts disable — no response expected
```

The **command dictionary** (specific commands, argument formats, error responses) is defined in firmware, not in this spec.

### Lane switching

Each module must select its assigned RX and TX data lines from the available lanes on the backplane, plus tristate its CTRL_RX response line. Unselected lanes must be high-impedance.

The implementation (FET bus switch, tristate buffers, analog mux, or other) is a module-level schematic decision. Requirements:

- MCU-controlled lane selection via 1-byte lane ID from Brain (v1 uses values 0–3; full byte accommodates future expansion to 8 lanes)
- Module hardware must support selection from all 8 lanes per direction — the backplane already wires SD[0:7] both ways, and the BOM difference between 1-of-4 and 1-of-8 selection is negligible
- High-Z on all unselected data lines
- 33 ohm series resistor on every module-driven line (audio data + CTRL_RX) for contention protection

**Initial exploration** — two candidate approaches evaluated during spec development:

- **FET bus switch (SN74CBT3251):** Bidirectional 1-of-8 mux, same part for RX and TX. ~5 ohm on-resistance, slightly weaker drive than active buffer. Already 1-of-8 — matches 8-lane provisioning.
- **Quad tristate buffer (74LVC125A):** Active CMOS drive, clean edges at 24.576 MHz. Unidirectional — TX side needs a separate input mux (e.g., 74CBT3253). Would need 8-lane mux on input side.

Decide at schematic time based on signal integrity measurements on the first prototype.

### Why not I2C?

I2C is designed for on-board communication, not across connectors. It's open-drain, capacitance-sensitive, and has no noise rejection. A UART-based multidrop bus is more robust across connectors, easier to implement on small MCUs (I2C slave is often finicky), and gives us a single protocol for the whole system.

## Layout Guidelines

- **Daisy-chain topology** for data and clock lines — route traces slot-to-slot in series (Brain → Slot 0 → Slot 1 → Slot 2 → Slot 3), not star from Brain. Stubs are connector vias only, not long branch traces. This minimizes reflections from unterminated stubs.
- **Buffer ICs near connector** — on each module, place the tristate buffer / bus switch IC immediately adjacent to the card-edge connector. Keep the trace from connector pin to buffer input as short as possible.
- **Ground pin interleaving** — each clock and data pin on the connector should have an adjacent GND pin (already specified in Slot Signals, reinforced here as a layout priority).
- **Validate TDM at 24.576 MHz on prototype** — 8-TDM-slot framing at 96 kHz produces 24.576 MHz BCLK. Verify signal integrity with a scope on the first prototype, probing at the last populated slot. Place **unpopulated footprints** for end-of-line termination resistors on the backplane (last slot, BCLK and data lines to GND via resistor). If signal integrity is fine, leave them empty. If edges are degraded, populate. This keeps the fix a BOM change, not a board respin.

## Module Addressing

ADDR[1:0] pins are hardwired per slot on the backplane (e.g., slot 0 = 00, slot 1 = 01, etc.). The module MCU reads these pins at boot and sets its control bus address accordingly.

## Module Detection and Readiness

Each slot has two status pins:

- **/DETECT** — passive. The module PCB shorts this pin to GND (jumper or trace). Pull-up on the backplane. Brain reads these pins to discover which slots are physically populated. No firmware involved.
- **/READY** — active. Pull-up on the backplane, active low. The module MCU drives /READY low once it has booted and is listening on the control bus. Brain waits for /READY before querying a detected module.

---

# 3. I/O Modules

## Universal Module Architecture

Every I/O module carries:

- A small MCU (STM32C0 recommended, or similar) that presents a **standard control bus interface**
- One or more **TLV320AIC3204** codecs (v1 standard). Each AIC3204 provides stereo ADC + stereo DAC on a single TDM serial port, with built-in analog PGA and BCLK PLL.
- Local analog circuitry (populated per module role)
- A 4-pin SWD header (SWDIO, SWCLK, GND, 3.3V) for firmware flashing — works with any ST-Link or clone, zero firmware complexity, non-negotiable for open hardware

The Brain doesn't know or care what codec is on the module. It speaks the standard control bus protocol; the module MCU translates to codec-specific register writes. This is the "build your module, plug and play" contract — a new module type means new module firmware only, no Brain changes.

Modules with external-facing connectors (RCA, 3.5mm, XLR) should include TVS diodes on signal pins for ESD protection.

### Codec: TLV320AIC3204 (v1 standard)

All v1 modules use the TLV320AIC3204 as their codec. Key properties:

- Stereo ADC + stereo DAC on one chip
- Built-in analog PGA: -12 to +20 dB (input gain before conversion)
- BCLK PLL — derives internal MCLK from BCLK, no external MCLK required
- TDM slave with configurable TDM slot offset (up to 8-TDM-slot frames)
- I2C control, two selectable addresses (addr pin)
- 96 kHz / 24-bit, 32-bit TDM slots
- ~$3–5 per chip at low quantities

Using one codec across all module types means one driver in module firmware, one BOM line for the codec, and builders stock one part. The ADC or DAC side can be left unused (unpowered) depending on the module's role.

### Module MCU Responsibilities

- Codec initialization and configuration (I2C to AIC3204, local to the module)
- Startup/shutdown mute (via codec registers; hardware mute via GPIO + FET is recommended as a nice-to-have for pop-free boot)
- Capability reporting (module type, channel count, supported sample rates, required power rails)
- Gain translation (Brain sends abstract gain values, MCU maps to codec PGA registers)
- Status reporting (clip detection, error flags)

### Multi-Codec Modules

A module may carry multiple AIC3204 chips on the same TDM lane using different TDM slot offsets. For example, 2× AIC3204 on one module gives 4-in/4-out within the fixed 8-TDM-slot frame:

- AIC3204 #1: TDM slots 0–1 (2 channels in + 2 channels out)
- AIC3204 #2: TDM slots 2–3 (2 channels in + 2 channels out)
- Both share BCLK/LRCLK, both drive/receive on the same SD lines during their assigned slots
- Different I2C addresses (AIC3204 address pin high/low)
- Module MCU inits both codecs, reports total channel count to Brain

This is internal to the module — the Brain sees "4-channel input + 4-channel output on 2 TDM lanes" regardless of whether it's one codec or four.

### Suggested v1 Module Topology

The first module to build is a **combined I/O module**: 2× AIC3204, 2 stereo input pairs (4 channels) + 1 stereo balanced output, single slot, 2 TDM lanes.

- **Input path:** RCA/3.5mm → input buffer → AIC3204 PGA → ADC → TDM out (SD_TO_BRAIN)
- **Output path:** TDM in (SD_FROM_BRAIN) → AIC3204 DAC → THAT1646 balanced line driver → XLR
- **Lane usage:** 1 RX lane (4 of 8 TDM slots, ADC data from both codecs) + 1 TX lane (2 of 8 TDM slots, DAC data to one codec's output stage)
- **Lanes remaining:** 2 spare — enough for DSP send/return

This is a suggested starting point, not a constraint. Simpler modules (single AIC3204, input-only or output-only) work with the same firmware and backplane. A module's analog population determines its role; the digital side is universal.

### Gain Control

The AIC3204's **digitally-controlled analog PGA** adjusts gain in the analog domain *before* the ADC. This is critical: a digital gain stage after conversion can't recover clipped signals or improve dynamic range.

- Range: -12 to +20 dB (AIC3204 PGA capability)
- Controlled by Brain via control bus (standard command)
- Controlled digitally for full recall

### Level Mapping

*Preliminary design targets — see Section 7 for the full gain structure. Output stage levels depend on final component selection.*

| Stage | Level |
|-------|-------|
| ADC full scale (0 dBFS) | 1.0 Vrms at PGA output |
| Consumer nominal at unity PGA | ~-10 dBFS |
| DAC full scale (0 dBFS) | ~1.0 Vrms (single-ended) |
| Balanced output (via THAT1646) | +4 dBu (1.23 Vrms) to +12 dBu (~3.1 Vrms), set by gain resistors |

### Balanced Output Stage (preliminary)

Modules with balanced XLR output use a balanced line driver after the AIC3204 DAC. The **THAT1646** is the current candidate — differential output, low distortion (-101 dBu noise floor, 0.0007% THD), fixed gain set by external resistors (+3 to +12 dB). Requires 12V analog supply. Final part selection and gain/level figures to be confirmed at schematic time.

### Hardware Mute (nice-to-have)

A GPIO-controlled analog mute (N-FET shorting output to GND through a resistor, default-muted via pull-down on the GPIO) guarantees silence during boot, crash, or brownout regardless of codec state. Most modern codecs handle soft-mute via registers, but a hardware mute adds a safety net during development. Cost: one GPIO, one FET, two resistors.

### Power

- 5V from backplane (digital: codec, MCU, logic)
- 12V from backplane (analog output stage, THAT1646 — required for balanced output modules)
- Local 3.3V regulator for MCU

## Future: Digital Input Module (USB / BT / SPDIF)

- Receiver (USB audio class, Bluetooth A2DP, SPDIF) → ASRC → TDM out to backplane
- ASRC is required because the source clock is independent of Brain's BCLK
- Module MCU manages receiver configuration and ASRC setup
- Same control bus interface as any other module
- May use a different codec/receiver IC — Brain doesn't care, control bus contract is the same

---

# 4. DSP Module (v2)

An effects send/return card. Analogous to an aux send / effects loop on a mixing console. **Deferred — not part of the first build**, but no longer architecturally blocked. Combined I/O modules free up TDM lanes: a single combined module uses 2 lanes, leaving 2 spare — exactly what DSP send/return needs.

## Interface

- One TDM lane in: Brain sends audio to DSP module (dedicated TDM lane)
- One TDM lane out: DSP module returns processed audio to Brain
- Control bus: Brain queries capabilities, reports latency, configures parameters

## Contract

The Brain treats the DSP module as a **black box**:

- Send audio in, get processed audio back
- Wet/dry mix is controlled by the Brain, not the DSP module
- The DSP module reports its pipeline latency to the Brain (fixed known value, or measured at boot)

## What's on the card

Anything that speaks TDM. The DSP module is implementation-agnostic:

- Another STM32H7 running custom DSP code
- An ADAU1452 (Analog Devices SigmaDSP)
- An FPGA
- A Teensy with the Audio library
- Anything else

This is a power-user extra. The mixer works without it.

---

# 5. Control Board

The Control Board provides the user interface. It is not in the audio path.

## Connection to Brain (via Backplane)

The Control Board plugs into its own connector on the backplane. It is **not** on the module control bus (CTRL_TX/CTRL_RX). The backplane routes two dedicated UARTs between the Brain and Control Board connectors. The Control Board also receives TDM data and clock lines from the backplane for passive audio snooping — it can eavesdrop on module bus traffic but never drives it.

Two independent UARTs:

- **UART_CMD** — command plane: parameter set/get, state queries, preset management
- **UART_DBG** — telemetry plane: meter data (RMS/peak/FFT bins), module status, developer logging

Independent fault domains: if the visualization code crashes, the command link stays up. If the Control Board resets entirely, the Brain continues mixing — Control resyncs on reconnect via `GET_STATE`.

**Protocol direction:** MIDI/DMX-inspired framing — simple, deterministic, byte-oriented. The same design philosophy as the module control bus. Detailed protocol spec TBD.

## Monitoring

Two complementary paths — neither consumes a Brain TDM lane:

### Parameter telemetry (UART_DBG)

Brain streams pre-computed data over UART_DBG: RMS, peak levels, basic FFT bins, limiter gain reduction, per-module status. Cheap to compute on the Cortex-M7 (single-digit percent CPU). The Control Board displays levels, meters, and module status from this stream alone — no audio decoding needed.

### Audio eavesdropping (passive snoop)

All TDM data lines are already fanned out to every slot on the backplane. The Control Board (or a future dedicated monitor module) can passively listen to any data line — high-impedance input, never drives, no tristate buffer needed. Brain tells the Control Board over UART_CMD which lane to snoop and the channel assignment (which slots carry which channels). The Control Board's own serial audio receiver decodes the audio for waveform/spectrum visualization.

This is a zero-cost tap: no TDM lane consumed on the Brain, no bus contention, no architectural changes. The Control Board just needs an MCU with a serial audio peripheral (I2S/TDM-capable).

### What the Control Board displays

- Per-module status (present, type, clip, PGA gain) — from UART_DBG
- Channel levels (RMS + peak) — from UART_DBG
- Limiter gain reduction — from UART_DBG
- Waveform / spectrum visualization — from passive audio snoop (when implemented)
- User selects monitor source: input N, output N, mix bus

## UI

- Presets (store/recall full system state including per-module PGA gains) — the Control Board owns preset storage. The Brain persists current parameters but does not manage presets. On preset recall, the Control Board sends the full parameter set to the Brain.
- Wi-Fi control (optional)
- Physical controls (encoders, buttons — TBD)
- Display (type and resolution TBD)

---

# 6. Power Board

## Input

USB power, supporting two tiers:

- **Tier 1 — 5V (no PD):** Any 5V source rated at **≥ 2A** (e.g., standard Raspberry Pi power supply). Brain, module MCUs, and codecs that run on 5V/3.3V operate normally. 12V rail is not available. Modules that require 12V are detected but not enabled — Brain marks them as "insufficient power" and logs via UART_DBG.
- **Tier 2 — USB-PD 15V:** Full operation. 12V LDO + 5V DCDC both active. All modules work.

This means builders can develop and test with any USB phone charger. A USB-PD source is only required when modules with 12V-dependent analog stages are installed.

## Generated Rails

| Rail     | Source                | Availability         | Purpose                              |
|----------|-----------------------|----------------------|--------------------------------------|
| 5V       | Passthrough or DC-DC  | Always (Tier 1 + 2)  | Digital supply (codec, MCU, logic)   |
| 12V      | LDO from 15V          | Tier 2 only (PD 15V) | Analog stages (optional per module)  |

Modules generate local 3.3V as needed.

The Power Board signals 12V availability to the Brain (GPIO or 12V voltage sense). The Brain uses this during module discovery to skip modules whose power requirements are not met.

## Sequencing

Validate VBUS stable → enable 5V → Brain boots → (if PD negotiated 15V) enable 12V → modules initialize.

## Current Budget (v1 estimate)

| Load               | Estimate              |
|---------------------|-----------------------|
| Brain (STM32H7)    | ~200 mA @ 5V          |
| I/O module (each)  | ~150 mA @ 5V + ~50 mA @ 12V |
| **v1 total (1 combined module)** | **~350 mA @ 5V, ~50 mA @ 12V (< 3W)** |

Tier 1 (5V @ 2A): Brain + 2 modules (5V-only, no balanced out) draws ~500 mA. Comfortable margin. Tier 2 (USB-PD 15V/3A = 45W): no concern. The 15V→12V LDO dissipates ~0.15W at 50 mA analog load (3V dropout × current). Acceptable for v1. If analog current grows significantly in future revisions, consider a switching pre-regulator or filtered buck converter for the 12V rail.

---

# 7. Gain Structure

*The analog stages (PGA, ADC/DAC mapping, output levels) are card-level design targets included here for reference. The system backplane is fully digital. Mix bus headroom and the master limiter are Brain firmware concerns.*

Gain is **distributed across modules**, not centralized.

## Signal Chain

```
External     Input Module          Brain              Output Module        External
Source    -> PGA -> ADC ->  TDM -> DSP (routing,  -> TDM -> DAC -> buffer -> Load
                                   EQ, limiter)
```

## Level Mapping

| Stage                         | Level                                    |
|-------------------------------|------------------------------------------|
| Consumer source nominal       | 0.316 Vrms (-10 dBV)                     |
| Consumer source "hot"         | ~1.0 Vrms                                |
| Input PGA range               | at least -12 to +20 dB (analog, control bus) |
| ADC full scale (0 dBFS)       | 1.0 Vrms at PGA output                   |
| Consumer nominal at unity PGA | ~-10 dBFS                                 |
| Brain DSP nominal program     | -18 to -12 dBFS                           |
| Brain DSP channel peaks       | up to -3 to 0 dBFS                       |
| Mix bus headroom              | +6 dB internal (prevents summing overload)|
| Master limiter                | Prevents DAC clip regardless of input     |
| DAC full scale (0 dBFS)       | ~1.0 Vrms SE (consumer output)            |
| Balanced output (via THAT1646) | +4 to +12 dBu (module adds +3 to +12 dB) |

## Design Principles

- Analog gain before conversion (preserves ADC dynamic range)
- Digital control for full preset recall
- Output level set by module hardware, not DSP
- Keep analog simple — gain is set by resistor ratios, tunable by component swap

---

# 8. Grounding

## Strategy: Single ground plane, liberal decoupling

All boards (backplane and modules) use a **single continuous ground plane**. No split analog/digital ground pours.

**Rationale:** At consumer/prosumer line levels, modern codecs achieve 100+ dB SNR with proper decoupling and layout discipline. Split ground planes introduce more problems than they solve when signals (TDM data, control bus) must cross domains — broken return paths create antennas. A single plane with careful layout achieves the same noise performance without the complexity.

## Backplane

- Single GND pour
- Multiple GND pins per slot on the connector (interleaved with signal pins for return-path integrity)
- Each clock and data pin should have an adjacent GND pin

## Modules

- Single GND pour per module PCB
- Layout partitioning: group analog components and traces physically apart from digital components and traces
- Do not route digital signals (BCLK, control bus) underneath sensitive analog traces (PGA input, ADC reference)
- Liberal decoupling: 10 uF + 100 nF at each codec analog power pin, 100 nF at each digital power pin

If noise is measured on a prototype, investigate per-module grounding refinements at that point.

---

# 9. System Behavior

## Power-Up Sequence

1. Power Board validates VBUS, enables 5V. If USB-PD negotiates 15V, enables 12V LDO.
2. Brain boots, initializes control bus UART
3. Brain scans /DETECT pins to discover populated slots
4. Brain waits for /READY from each detected module (timeout → mark slot as failed)
5. Brain queries each ready module via control bus: type, channel count, capabilities, supported sample rates, required power rails, protocol version. Protocol version is exchanged once at discovery — not on every command.
6. Brain checks compatibility: available power rails (5V always; 12V only if PD negotiated 15V) and sample rate support (module must report 96 kHz). Modules that fail either check are skipped and logged via UART_DBG.
7. Brain assigns each enabled module a TDM lane (RX for inputs, TX for outputs) in backplane order (lowest slot first). If more modules request lanes than are available (4 max), excess modules are skipped and logged via UART_DBG. The Control Board may display this as an error. Brain tells each assigned module which lane to use. Module enables its tristate buffer on the assigned lane.
8. Brain initializes TDM clocks — one BCLK/LRCLK pair at 24.576 MHz, 8-TDM-slot framing, 96 kHz. Configures serial audio peripherals: direction (RX/TX).
9. Brain sends configuration to each module (gain, mute state) from stored parameters
10. Module MCUs initialize their codecs (using local I2C/SPI)
11. Brain sends `ENABLE` to each configured module. Module unmutes only on `ENABLE`. Modules must not pass audio until enabled.
12. Audio flows — Brain enters steady-state mixing loop

## Steady-State Operation

- DMA continuously transfers TDM audio between Brain and modules
- Brain processes audio in block callbacks (routing, EQ, limiter)
- Control Board adjusts parameters via UART_CMD
- Brain streams meter data to Control Board via UART_DBG
- Brain polls module status via control bus (clip flags, error state) periodically

## Error Recovery

- **Brain CPU stall:** IWDG fires within 50 ms, system resets and restores last persisted parameters.
- **Module unresponsive:** If a module stops responding to control bus polls (timeout TBD), Brain asserts /RESET on that slot. Module MCU reboots, Brain re-configures it with its existing lane assignment — no system-wide re-enumeration. Audio on other slots is unaffected.
- **CTRL_RX bus lockup:** If a module MCU crashes mid-response with its tristate buffer still enabled, CTRL_RX is held hostage. Firmware must implement a response timeout — if no valid response arrives within the timeout window, Brain assumes the bus is stuck and asserts /RESET on the addressed slot. Timeout value TBD during firmware development (expected order: low ms).
- **Graceful shutdown / error mute:** Brain can broadcast `DISABLE` to mute all modules before a controlled shutdown or in response to a system-level error. Modules must mute immediately on `DISABLE`.

## Control Board Reset

Brain is unaffected. When the Control Board reconnects, it sends `GET_STATE` and the Brain responds with the full current parameter set. UI resyncs without audio interruption.

## Module Insertion

Modules are not hot-pluggable (no hot-plug protection on TDM data or power). System must be powered down to add or remove modules. On next boot, Brain re-discovers the new configuration.

---

# 10. Open Decisions

| Decision                         | Notes                                                        |
|----------------------------------|--------------------------------------------------------------|
| Exact STM32H7 variant            | H743 vs H753; dev board constraints                          |
| ~~Codec selection~~              | **Resolved:** TLV320AIC3204 for all v1 modules (stereo ADC+DAC, analog PGA, BCLK PLL, TDM with TDM slot offset). Balanced output modules add THAT1646 line driver. |
| Module MCU                       | STM32C0 recommended (or similar). Must have UART (921600 baud) + I2C/SPI + GPIO |
| ~~Connector format~~             | **Resolved:** Shrouded box headers, 2.54mm pitch. Same connector type for all board-to-board interfaces (I/O module ↔ backplane, Brain ↔ backplane, Control Board ↔ backplane). Pin count sized per interface (I/O slots largest — exact size TBD after pin map; smaller for Brain and Control Board). Mechanical retention via front panel screw to chassis — no connector latch. |
| Backplane physical layout        | Number of slots, board dimensions, mounting                  |
| Control bus CRC                  | Optional CRC suffix on control bus frames. Format TBD.       |
| ~~Word length~~                  | **Resolved:** 32-bit TDM slots, 24-bit audio left-justified, 8 LSBs zero |
| Control Board platform           | MCU, SBC, display type                                       |
| DSP module platform (v2)        | ADAU1452, second STM32H7, FPGA, etc.                        |
| Ground topology refinement      | Single plane is the starting point. Revisit if noise is measured on prototype. |

