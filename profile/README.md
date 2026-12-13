# aasrc

aasrc is where the Adiabatic Analysis project shares its software and documents, on reversible (adiabatic) logic
circuits. The project's main page is [revcomp.org/aa-project](https://revcomp.org/aa-project/).

- **[4LAL](https://github.com/aasrc/4LAL)**: a synthesizer that turns a logic function into ngspice decks of 4LAL
  (quad-rail 2LAL), with a cell library, unit-test benches, and decks and simulation results for twenty published
  benchmarks.
  [README](https://github.com/aasrc/4LAL#readme) · [Tutorial](https://github.com/aasrc/4LAL/blob/main/TUTORIAL.md) ·
  [Results](https://github.com/aasrc/4LAL/releases)
- **[walker](https://github.com/aasrc/walker)**: a static checker that reads a 2LAL or 4LAL ngspice deck and, without
  simulating it, reports where the circuit breaks the adiabatic rules and writes out the logic it computes.
  [README](https://github.com/aasrc/walker#readme)
- **[layout](https://github.com/aasrc/layout)**: a flow that lays out a 4LAL ring in SkyWater's open sky130 process
  with open-source tools (Magic, OpenROAD, netgen): the cell, placement and routing, DRC and LVS, and an ngspice
  simulation of the circuit with the routed wires' capacitances.
  [README](https://github.com/aasrc/layout#readme)
- **[Notation](https://github.com/aasrc/.github/blob/main/notation.md)**: the notation these repositories share for rails,
  power clocks, waveform pictograms and logic equations.
- **Use with AI**: clone a repository into a Claude Code or Codex session (a paid account is needed) and ask the AI to
  look for AGENTS.md files.

Software under the Apache License 2.0; the notation under CC BY 4.0.

Contact: Erik DeBenedictis, Zettaflops LLC, erikdebenedictis@zettaflops.org or zettaflopsllc@gmail.com.
The software was written by Claude (Anthropic's AI model), directed by Erik DeBenedictis.
