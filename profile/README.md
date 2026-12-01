# aasrc

Adiabatic circuits as source: ngspice netlists of reversible (adiabatic) logic, with the Python that writes, checks, draws and
simulates them, made to be worked on with an AI coding assistant.

## [4LAL](https://github.com/aasrc/4LAL): bolt-ons for 2LAL and quad-rail 2LAL

Michael Frank's 2LAL builds two-input AND and OR gates, so a wider function is a tree of them, and the intermediate values of
the tree are carried in registers until they are decomputed. A *bolt-on* computes a wider function in one gate and returns
its internal nodes to rest with a *twin* network [Younis-94], so nothing intermediate is carried. With bolt-ons, quad-rail 2LAL
(*4LAL*) needs 2.7x fewer t-gates than [Zulehner-19]'s fully pipelined circuits, as the geometric mean over its twenty
benchmarks (built, with up to five t-gates in series).

The repository holds the synthesizer, a library of cells and bolt-ons with unit-test benches, drawing programs that check each
picture against its netlist, ngspice decks for every benchmark, and the results of simulating them.

- **[README](https://github.com/aasrc/4LAL#readme)**: what it is and how to get started (Python 3, Pillow, ngspice).
- **[Tutorial](https://github.com/aasrc/4LAL/blob/main/TUTORIAL.md)**: one benchmark built with 2 to 6 t-gates in series,
  checked and simulated.
- **[Exercises](https://github.com/aasrc/4LAL/blob/main/EXERCISES.md)**: further constructions, with their answers.
- **[AGENTS.md](https://github.com/aasrc/4LAL/blob/main/AGENTS.md)**: for Claude Code, Codex and the like.
- **[Results](https://github.com/aasrc/4LAL/releases)**: the ngspice logs behind the tables, as a dated archive.

Apache License 2.0.

## Contact

Erik DeBenedictis, Zettaflops LLC: erikdebenedictis@zettaflops.org or zettaflopsllc@gmail.com.

The software was written by Claude (Anthropic's AI model), directed by Erik DeBenedictis.

References:
- [Younis-94] S. G. Younis, *Asymptotically Zero Energy Computing Using Split-Level Charge Recovery Logic*, Ph.D. thesis,
  MIT, 1994.
- [Zulehner-19] A. Zulehner, M. P. Frank, R. Wille, "Design automation for adiabatic circuits," ASP-DAC 2019
  (arXiv:1809.02421).
