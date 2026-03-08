# ThunderBus — Naming Conventions

The Pantheon codenames from the [manifesto](../MANIFESTO.md) are the
canonical names used across hardware, firmware, and documentation.

## Hardware: Core vs. Pantheon

Two categories of boards:

**Core boards** — the fixed infrastructure. One of each in every system.

| Codename     | Directory            | What it is                      |
|--------------|----------------------|---------------------------------|
| zeus         | hardware/zeus/       | Brain (bus master, mixer)        |
| styx         | hardware/styx/       | Backplane                        |
| prometheus   | hardware/prometheus/ | Power board                      |
| apollo       | hardware/apollo/     | Control board (ESP32, web UI)    |

**The Pantheon** — slot modules. Five archetypes, each with variants.

| Archetype    | Direction        | What it is                          |
|--------------|------------------|-------------------------------------|
| artemis      | analog → bus     | Analog input (mic, line, DI, phono) |
| heracles     | bus → analog     | Analog output (XLR, headphone, monitor) |
| charon       | digital ↔ bus   | Digital audio bridge (USB, SPDIF, ADAT, BT, Dante) |
| orpheus      | control ↔ bus   | Control bridge (MIDI, CV/gate, OSC) |
| dionysus     | bus → bus        | DSP effects send/return (v2)        |

### Variant naming

Single-role boards use `archetype-variant`:
`artemis-mic`, `artemis-phono`, `heracles-xlr`, `heracles-hp`,
`charon-usb`, `orpheus-midi`.

Each variant gets its own directory under the archetype:
`hardware/pantheon/artemis/artemis-mic/`

### Multi-role boards (Hydra)

Boards that combine two or more archetypes are **hydra** designs — many
heads, as many roles as you need on one PCB. Each hydra board gets its
own codename from the roster.

### Naming your own module

If you're designing a module for ThunderBus, here's how to name it:

**Reference design variant** — if you're adding a variant to an existing
archetype in this repo, use `archetype-variant`: `artemis-ribbon`,
`charon-adat`, `heracles-monitor`. Follow the directory conventions above.

**Hydra (multi-role) board** — pick a name from the
[roster](ROSTER.md) or invent your own. The only requirement is that it
doesn't collide with an existing Pantheon codename.

**Community / third-party board** — your repo, your name. No restrictions.
If it speaks the bus spec, it's a ThunderBus module. An `awesome-thunderbus`
list links to community designs.

**When to use a Pantheon name:** Pantheon codenames (artemis, heracles,
charon, orpheus, dionysus) are reserved for the reference designs in this
repo. Community modules should use their own names — pick from the roster
for inspiration, or go entirely off-mythology.

## Firmware

| Codename     | Directory                   | What it is                              |
|--------------|-----------------------------|-----------------------------------------|
| hermes       | firmware/zeus/lib/hermes/   | Control bus protocol (framing, commands) |

Hermes is the only firmware library with a codename — it's a real shared
library used by both Zeus and all Pantheon modules. Everything else is
just firmware running on its respective board. Name things when they earn it.

## Source Code

- File names: lowercase codename. `hermes.c`, `hermes.h`.
- Namespacing: prefix public symbols with the codename.
  `hermes_send()`, `hermes_parse()`.
- No abbreviations of codenames. `hermes`, not `hrm`.

## Repo Layout (suggested)

```
thunderbus/
  hardware/
    zeus/                — Brain board
    styx/                — Backplane
    prometheus/          — Power board
    apollo/              — Control board
    pantheon/
      artemis/           — Analog input archetype
        artemis-mic/     — Mic preamp variant
        artemis-line/    — Line input variant
      heracles/          — Analog output archetype
        heracles-xlr/    — Balanced line output variant
        heracles-hp/     — Headphone output variant
      charon/            — Digital audio bridge archetype
        charon-usb/      — USB variant
      orpheus/           — Control bridge archetype
        orpheus-midi/    — MIDI I/O variant
      dionysus/          — DSP (v2)
  firmware/
    zeus/                — Brain firmware (STM32H7)
      lib/
        hermes/          — Control bus protocol
    pantheon/
      artemis-mic/       — Mic preamp firmware (STM32C0)
      heracles-xlr/      — Output firmware (STM32C0)
      ...                — One per variant
    apollo/              — Control board firmware (ESP32)
  spec/                  — Design specification
  docs/                  — Guides, pinouts, BOMs
```

## General Rules

- Use codenames in code, schematics, and docs. Not "brain_module" or
  "control_board" — `zeus` and `apollo`.
- The spec uses plain English names (Brain, backplane, Control Board)
  for clarity. Code uses codenames. Both are correct in their context.
- Third-party module designers pick their own names. The Pantheon names
  are for the reference designs.
