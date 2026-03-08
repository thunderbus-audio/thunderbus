# The ThunderBus Manifesto

**Audio gear should hit like a blunderbuss.**

Hephaestus had his forge. You have yours — a soldering station, a
stack of PCBs, and a reason to build something that sounds exactly
the way you want it to.

Pro audio is closed or costs a fortune. DIY audio is brilliant but
solitary — one builder, one box, one purpose. There's no open
foundation where your module works with mine, where a preamp designed
in Berlin slots into a mix bus built in São Paulo.

ThunderBus is that foundation. An open-hardware modular platform — a
digital TDM backplane that lets you build mixing consoles, stage boxes,
studio interfaces, and things nobody has thought of yet, out of
swappable modules that snap together and just work.

---

## The rules are simple:

**Open. All of it.** The TDM protocol, the control bus, the slot
pinout — published, forkable, forever. Schematics, PCB layouts, BOMs,
firmware. KiCad files you can open. Code you can build with free tools.
No asterisks. No "open until we get traction." If you can't inspect it,
modify it, and rebuild it, it's not open.

**Modules, not monoliths.** Snap boards into a backplane — they find
their slots, sync their clocks, route their audio. Swap what you need,
leave out what you don't.

**Built to be built.** Every module is a board you can hand-solder
or order assembled from any PCB house. Clean reference designs,
components chosen for sound — it works out of the box, but every
default is a starting point.

**Your card, your rules.** The bus carries digital audio and a
control protocol — that's the whole contract. Pick your codec,
design your own analog front-end, run your own DSP. A new module
means new module firmware, not a Brain update. If it meets the bus
spec, it plugs in and it works.

**Sell what you build.** Design a killer preamp module and want to sell
assembled boards? Do it. Build complete ThunderBus systems for studios?
Do it. MIT-licensed firmware, CERN-OHL-P hardware. The ecosystem grows
when people can make a living in it — and contribute back.

---

## The Pantheon

Every module carries a name from the forge.

**Zeus** — the Brain. Bus master, clock lord, audio mixer. Commands the
backplane, routes every signal, holds the mix together. When Zeus speaks,
every slot listens.

**Styx** — the backplane. The river that connects all realms. TDM lanes
flow through it, carrying audio between gods. Passive, eternal,
indifferent — Styx doesn't care what you plug in, only that it meets
the crossing toll.

**Prometheus** — the power board. Stole fire from USB and delivered it to
every slot. Clean rails, star topology. Run on a phone charger while you
prototype — Prometheus doesn't judge. Plug in a proper supply when you're
ready for the full analog rail.

**Apollo** — the controller. God of prophecy and light — sees everything
the sun touches. Presets, configuration, system state — Apollo remembers
how you like it. A web interface putting the entire mix at your
fingertips from any device on the network.

**Artemis** — analog input. Goddess of the hunt — quiet, precise, never
misses. Mic pres, line inputs, DI boxes, phono stages — she tracks
down every signal in the wild and drags it onto the bus.

**Heracles** — analog output. Greatest hero, all muscle, never quit.
Balanced line drivers, headphone amps, monitor controllers. When audio
leaves the bus, it leaves swinging — differential, low-distortion,
built to push signal into long cable runs without flinching.

**Charon** — the digital bridge. Ferryman of the dead, carrying souls
across the river Styx for a coin. USB, SPDIF, ADAT, Bluetooth, Dante —
Charon ferries digital audio on and off the backplane. No questions
asked, just pay the toll.

**Orpheus** — the control bridge. Greatest musician in all mythology —
his lyre moved gods and stones alike. MIDI, CV/gate, OSC — Orpheus
conducts the orchestra while the rest of the pantheon plays.

**Dionysus** — the DSP engine. God of wine and altered states. Reverb,
delay, chorus, compression — Dionysus bends reality until it sounds
better than the original. Effects send/return without leaving the bus.
An optional boon for those who want to get weird.

**Hermes** — the control bus protocol. Messenger of the gods — the
wire-level language modules speak to coordinate. Slot assignments, gain
changes, meter data. Human-readable, terminal-friendly. Plug in a logic
analyzer and you can read the conversation — just don't blink.

Each module is a boon. Rack them, stack them, reconfigure between shows.
The pantheon assembles differently every time — and every time, it
sounds exactly the way you built it to.

---

**No walled garden.** Your modules don't need anyone's approval — if they
meet the bus spec, they work.

**No finish line.** The spec evolves. The modules multiply. The community
decides what gets built next.

The bus is the platform. The modules are yours.

Fire up the forge. Build something loud.

*— ThunderBus, 2026*

---

[The spec](docs/SPEC.md) ·
[The codenames](docs/CONVENTIONS.md) ·
[The roster](docs/ROSTER.md)
