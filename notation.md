# Notation for reversible and adiabatic logic

Zettaflops LLC. Draft of 2026-12-04.

As reversible and adiabatic logic become more widely used, their new concepts need to be expressed in many media, from
PDF and Word documents at one extreme to ASCII-only tools, such as ngspice decks, at the other. This document gives its
authors' notation for these concepts. It is offered publicly as a key for readers of the authors' documents, and as an
example that other authors may follow.

## Contents

The notation covers:

* rails, lines and power clocks, and their names;
* waveform pictograms: a waveform's shape, driven waveforms, digit codes for ngspice decks, waveforms with variable data,
  and pictograms as an algorithm's data structure;
* logic equations in each medium, and how they index time and position.

## Terms

* **Tick**: one ramp time. A 2LAL power clock's period is four ticks.
* **Rest level**: ground on a T rail, Vp on a C rail. A **pulse** is an excursion from the rest level and back.
* **Line**: a dual-rail pair of wires, xT and xC, where xC is the voltage complement of xT. In 4LAL (quad-rail 2LAL), a
  line also has a negation line, nxT and nxC.

## Rails, lines and power clocks

Following Frank's convention [Frank 2020], a wire may stand for a dual-rail pair, depending on context, and a t-gate rectangle
for a pair of t-gates that pass both rails on the short side of the rectangle. A control is therefore one signal, entering the box on the long side whose T and C rails drive the
complementary gates of each t-gate, and a bubble exchanges those rails.

The logical inversion of a data signal d is another signal, with its own dual-rail pair. Typeset documents write it with
a minus sign, −d (the value 1 − d); plain text and equations write `!d`, as in C and Verilog; netlists put n before the
line's name (ndT, ndC). Inversion is not the C rail: d's C rail is the voltage complement of d's T rail, while −d is a
different line.

| meaning | plain text and netlists | typeset |
|---|---|---|
| true rail of x | `xT` | x̂, a circumflex (LaTeX `$\hat{x}$`) [Frank 2020] |
| complement rail of x | `xC` | x̆, a breve, not a caron (`$\breve{x}$`) [Frank 2020] |
| negation line of x | `nxT`, `nxC` | −x̂, −x̆ |
| power clock k | `Pk`: `P0` to `P3` (subcircuits take them as ports `L0` to `L3`) | φ with subscript k |

Combining Unicode marks are not used in plain text: they break in netlists, in fixed-width fonts and in search.

## Waveform pictograms

Waveforms are written as pictograms in a class and subclass structure: a base class for a waveform's shape, and
subclasses that add meaning to it.

### Waveform shape (the base class)

The base class represents the shape of a waveform as an oscilloscope would show it, in fixed-width ASCII with one
character per tick: `/` for a rising ramp, `-` for a high DC level, `\` for a falling ramp and `_` for a low level. The
waveform is presumed to be periodic. The four 2LAL power clocks are therefore:

```
clock            P0     P1     P2     P3
tick            0123   0123   0123   0123
pictogram       /-\_   _/-\   \_/-   -\_/
```

The hyphen as a high level is a concession to the limits of ASCII, chosen because, of ASCII's horizontal lines, it sits
highest. The aim is to persuade people to read `-` as a high level, rather than to rewrite every tool that works in
ASCII.

Three operations are simple on pictograms. Complementing a waveform turns its picture upside down: `/` and `\` exchange,
as do `-` and `_` (and `^` and `v`, below). Delaying a waveform by one tick rotates its pictogram one character to the
right, as P0 delayed is P1. Reversing time reads the pictogram from right to left, with `/` and `\` exchanged.

### Driven waveforms

Circuits that create waveforms use a subclass of the base class:

| glyph | meaning |
|---|---|
| `/` `\` | the node ramps up, down |
| `^` `v` | driven high, driven low |
| `-` `_` | at a level, not driven (floating where it was left) |
| `~` | at a level set by stranded charge |
| blank or `?` | unknown (in algorithms) |
| `E` | an error value |

The `-` and `_` glyphs can often be inferred from their neighbors: a node is high after `/` and low after `\`.

A driven waveform is assumed to have a "hangover" of about half a tick on either side of each driven glyph. The fastest
legal waveform is therefore `/-\_/-\_/-\_`; the waveform `/\/\/\` is illegal, because the hangovers of adjacent ramps
conflict. An S2LAL clock is `/-^-\_v_`: both its ramps and its DC drives hang over, meeting in the middle to give
continuous drive.

As a consequence of these rules, most signals in the published literature fall into two classes: those driven only on
even ticks, and those driven only on odd ticks.

### Digit codes for ngspice decks

It is sometimes useful to pass a waveform to ngspice in a form that (a) a deck can use to build circuits from the
waveform's structure and (b) a person can read with a little training. ngspice was not designed for this, but its
features allow it: each glyph of a driven pictogram maps to a decimal digit, so the pictogram becomes an integer, and the
deck extracts each digit by integer division and uses it in `.if ()` conditionals. The mapping below is exact and
invertible for pictograms of k ≤ 12 ticks [DeBenedictis 2026].

| digit | meaning |
|---|---|
| `9` | driven low (mnemonic: 9 is the digit below 0) |
| `0` `1` `2` `3` | a ramp: the transition of the 2LAL power clock P0, P1, P2 or P3 in this tick |
| `4` | driven high (mnemonic: 4 is the digit above 3) |
| `5` | not driven (by convention: the digits 5 to 8 all have this meaning) |

For example, the S2LAL power clock P0:

```
tick            0123456701234567
P0 digit code   0545259505452595
P0 pictogram    /-^-\_v_/-^-\_v_
```

The digits 0 to 3 do not map one to one onto `/` and `\`: the tick decides. Power clock Pd rises in the ticks t where
(t − d) mod 4 = 0 and falls where (t − d) mod 4 = 2. Digit d at tick t is therefore `/` when (t − d) mod 4 = 0 and `\`
when it is 2; conversely, `/` at tick t is the digit t mod 4, and `\` at tick t is the digit (t + 2) mod 4.

### Waveforms with variable data

A waveform that carries data is written as a pictogram, with optional text beside it describing the data. The pictogram
holds framing, ticks at a fixed level, and data-bearing sections, in which a 0 is a DC level and a 1 is a pulse: a ramp
to the data level, one or more ticks there, and a ramp back. The data level is written `=`, whose two bars stand for the
two levels, 0 and 1.

At one glyph per tick, the pictogram is made of:

| glyph | meaning |
|---|---|
| `=` | data plateau: the pulse's far level when the bit is 1, the rest level when it is 0 |
| `/` `\` | the node ramps up, down; beside an `=`, when the bit is 0, the ramp does not happen and the node holds its level |
| `-` `_` | at a level, not driven (floating where it was left) |
| blank or `?` | unknown (in algorithms) |
| `E` | an error value |
| a name | a name may stand between `=` glyphs, as in `_/=nam=\`: it names the data plateau, which extends through the name. Only a name goes there, never an expression |

The text beside the pictogram may describe the data further. For example:

* `_/=\_/=\   x y=a&b`: the waveform carries two bits, with no room for names inside it, so the text names the first x and
  the second y, which it defines as a&b.
* `_/==a==\`: the characters between the `=` glyphs are a name, and the plateau is at the level of a. Only a name goes
  there; an expression goes beside the pictogram, as in `_/==y==\   y=a&b`, because several of its characters have other
  meanings inside a pictogram (`^` is "driven high", and `-` and `_` are levels).

### Pictograms as a data structure for algorithms

The pictogram of the base class records what an oscilloscope would show. An algorithm that follows a circuit tick by
tick, such as a static checker, can use pictograms as its working state: one pictogram per node, one glyph per tick, each
glyph written when the algorithm decides it. For that use the glyph set is extended, as a further subclass of the base
class. The `~`, blank or `?`, and `E` rows of the table under "Driven waveforms" belong to this extension.

| glyph | meaning to an algorithm |
|---|---|
| `/` `\` `^` `v` | driven: ramping up, ramping down, held high, held low (as for driven waveforms) |
| `-` `_` | not driven: holding the level it was left at |
| `~` | not driven: holding stranded charge. `~` means nothing else |
| blank or `?` | not decided, or unknown |
| `E` | an error found at this node in this tick |

Four rules make the extension a data structure that both a program and a person can read:

* **One glyph per node per tick.** The algorithm's state in a tick is a column of glyphs, and its record of a node is a
  row that reads as a waveform.
* **An order on the glyphs, if the algorithm needs one.** An algorithm may let a node's glyph only rise as it learns more,
  for example unknown < `~` < a driven glyph < `E`, so that its result does not depend on the order in which it visits
  the circuit. The order belongs to the algorithm, which should state it.
* **Data as conditions.** With variable data, a node's glyph in a tick may depend on the inputs: the algorithm holds one
  glyph per condition (`/` where a, `_` where !a), and the `=` form prints the result compactly (`_/=a=\`).
* **Errors beside the pictogram.** An error's condition is written to the right of the pictogram, as text:
  `_/E=\   E where a & !b`.

An algorithm that uses these glyphs should say which of them it uses and what produces each one.

## Equations in each medium

| meaning | plain text (comments, terminal) | ngspice `.control` `let` | Verilog | typeset |
|---|---|---|---|---|
| not | `!a` | `(a eq 0)` | `!a` | −a (1 − a) |
| and | `a & b` | `a & b` | `a & b` | a ∧ b |
| or | `a \| b` | `a \| b` | `a \| b` | a ∨ b |
| exclusive or | `a ^ b` | `a ne b` | `a ^ b` | a ⊕ b |
| group n in time | `a{n}` | | `a_n` | a{n} |
| bit i of a register | `a[i]` | | `a[i]` | a with subscript i |

In ngspice expressions `^` is a power, so equations in Verilog form cannot be pasted into a `let`. In a pictogram `^` is
"driven high", and in an equation it is exclusive or; the two meanings never meet, because an expression is always written
beside a pictogram, never inside it.

## Time and position

* Square brackets index position and curly braces index time. `a[i]` is bit i of a register. `a{n}` is the bit a line
  carries in its n'th group of four ticks: `a{0}` is the first (a pulse or not), `a{1}` the next, and so on. Curly braces
  were chosen because they are otherwise unused; they are not legal in Verilog names, where `a{n}` becomes `a_n`.
* A block of logic starts at tick 0, and its latency is stated in ticks ("inputs at tick 0, outputs at tick 1"), since a
  tick is less than a group.
* A block with state gives equations across groups, such as `y{k+1} = a{k}` for a delay of one group.

## References

[DeBenedictis 2026] E. P. DeBenedictis, "Kinetic inductors enable reversible logic," arXiv:2607.10046, 2026.

[Frank 2020] M. P. Frank, R. W. Brocato, B. D. Tierney, N. A. Missert, A. H. Hsia, "Reversible Computing with Fast, Fully
Static, Fully Adiabatic CMOS," *Proc. IEEE ICRC 2020*, pp. 1–8,
doi:10.1109/ICRC2020.2020.00014; arXiv:2009.00448.

## License

Copyright 2026 Zettaflops LLC. This document is licensed under the Creative Commons Attribution 4.0 International
License (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/. You may copy, adapt and use the notation, in any
medium and for any purpose, provided you give credit.
