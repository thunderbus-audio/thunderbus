# ThunderBus

An open-hardware modular audio platform. A digital TDM backplane,
swappable modules, and the freedom to build mixing consoles, stage
boxes, studio interfaces, and things nobody has thought of yet.

v1 bus: 4 TDM lanes, 8 channels per lane, 32 channels at 96 kHz / 24-bit.
The backplane wires 8 lanes — 2× what the v1 Brain uses — so the bus
is already provisioned for future expansion without a board respin.

**[Read the manifesto.](MANIFESTO.md)**

---

## Project Status

ThunderBus is in the design phase. The architecture is mapped out and
the core spec is written — but open questions remain and nothing has
been built yet. Hardware and firmware are next.

### What exists

| Document | What it is |
|----------|------------|
| [Manifesto](MANIFESTO.md) | Why this exists, what it stands for |
| [Design Specification](docs/SPEC.md) | Full system spec — Brain, backplane, modules, power, boot sequence |
| [Naming Conventions](docs/CONVENTIONS.md) | Codenames, directory layout, how to name your own module |
| [Roster](docs/ROSTER.md) | Greek mythology naming pool for boards, modules, and tools |

### What's next

- Schematics (KiCad)
- Prototype PCB — Zeus (brain) + first module
- Firmware skeleton (STM32H7)

---

This is a one-person project, built in whatever time I can find. Progress
will be what it will be. But the spec is real, the design is honest, and the
whole thing is here in the open because I'd rather build this with a few
fellow souls than alone.

If any of this resonates — pull up a chair.

---

## License

Firmware: MIT. Hardware: CERN-OHL-P. Build it, sell it, fork it.
