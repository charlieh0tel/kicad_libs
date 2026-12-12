# kicad_libs

charlieh0tel@'s KiCad symbols, footprints and 3D models, with the parts'
datasheets.  A part's symbol, footprint, model and datasheet are added
and changed together, in one commit.

| Path | What |
|---|---|
| `symbols/NAME.kicad_sym` | a symbol library |
| `footprints/NAME.pretty/` | its footprints |
| `3dmodels/NAME.3dshapes/` | their models |
| `datasheets/VENDOR/` | the parts' datasheets and drawings, as PDF, by maker |
| `tools/` | helper scripts |

| Library | What |
|---|---|
| `ch` | assorted parts |
| `candlelight` | from [candleLightFD](https://github.com/linux-automation/candleLightFD) |
| `molex_microlock_plus` | Molex Micro-Lock Plus connectors |

Models and datasheets are in Git LFS: install `git-lfs` before cloning.

A footprint names its model by its path from the footprint's own
library directory, `../../3dmodels/NAME.3dshapes/PART.stp`, which KiCad
resolves through the `fp-lib-table` entry the footprint came from: no
path variable is needed for the models.

## Use globally

Clone this repository, add a path variable `CH_KICAD` pointing at it
(*Preferences → Configure Paths*), and add each library to the global
tables:

```
(lib (name "ch")(type "KiCad")(uri "${CH_KICAD}/symbols/ch.kicad_sym")(options "")(descr ""))
(lib (name "ch")(type "KiCad")(uri "${CH_KICAD}/footprints/ch.pretty")(options "")(descr ""))
```

## Use from a board's repository

As a git submodule beside the KiCad project, so nothing the board uses
is outside its repository:

```
git submodule add -b main git@github.com:charlieh0tel/kicad_libs.git kicad_libs
```

In the board's `sym-lib-table` and `fp-lib-table`, give each library by
its path from the KiCad project:

```
(lib (name "ch")(type "KiCad")(uri "${KIPRJMOD}/kicad_libs/symbols/ch.kicad_sym")(options "")(descr ""))
(lib (name "ch")(type "KiCad")(uri "${KIPRJMOD}/kicad_libs/footprints/ch.pretty")(options "")(descr ""))
```

## Tools

- `tools/junction.py N RADIUS [-w WIDTH] [-a START_DEG] [-k]`: prints
  the coordinates of N evenly spaced radial lines (or polygons of width
  WIDTH), e.g. for the RF junction footprints.  `-k` flips Y for KiCad.
