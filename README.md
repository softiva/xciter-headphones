# Xciter headphone corrections

The headphone corrections that ship in the Xciter music player for Android and iPhone: 9,391 presets for 4,094 models. It is a changed copy of
[OPRA](https://github.com/opra-project/OPRA), the open database of headphone corrections started by Roon Labs, and it is published here so that anyone can take it, change it and pass it on.

| File | What |
|---|---|
| `headphones.json` | The list, to be read |
| `headphones.bin` | The same list, packed as the apps ship it |

## License

[Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/), see [LICENSE](LICENSE). You may copy the list, change it and pass it on, also commercially, if you name the
source and keep this license. It covers the list only, not the Xciter apps.

## Source

OPRA as of 2026-12-23, commit `65bd1a0`. Each preset names who created it (`creator`), among them oratory1990 and [AutoEq](https://github.com/jaakkopasanen/AutoEq) by Jaakko Pasanen, and for AutoEq
whose measurement it was made from (`measurer`).

## What was changed

- Some sources were left out.
- The words in brackets behind a model's name stand with the preset, and names that differ only in capitals, spaces and hyphens are one, so all versions of a model are together.
- What OPRA holds twice, number for number, is here once.
- The presets of a model are in the order the apps show them.
- A low pass of 12 dB per octave has a Q of 0.7071, which OPRA does not give.
- Frequencies, gains, Q and preamps are OPRA's own.

## Format

A filter in `filters` is its kind, frequency in Hz, gain in dB and Q: `P1000,-2.5,1.41`. The kinds are `P` bell, `L` low shelf, `H` high shelf and `C` low pass, whose gain is 0. `preampDb` is applied before the
filters. `opra` is the product's name in OPRA, and `link`, where there is one, leads to the author's own document for the preset.

`headphones.bin` is raw deflate of UTF-8 lines, with tabs between the fields and `;` between the filters:

```
XCITER-HEADPHONES  1  <date>  <commit>
M  <maker>  <model>                                        a model; its presets follow, the recommended one first
P  <creator>  <measurer>  <what it is for>  <preamp dB>  <filters>
```

Names of headphones and makers belong to their owners, who have nothing to do with Xciter. The list comes with no warranty.
