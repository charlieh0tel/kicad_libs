# kicadlib

Impulse's KiCad symbols, footprints and 3D models, with the parts'
datasheets.  A part's symbol, footprint, model and datasheet are added
and changed together, in one commit.

| Path | What |
|---|---|
| `symbols/NAME.kicad_sym` | a symbol library |
| `footprints/NAME.pretty/` | its footprints |
| `3dmodels/NAME.3dshapes/` | their models |
| `datasheets/VENDOR/` | the parts' datasheets and drawings, as PDF, by maker |

## Use from a board's repository

As a git submodule beside the KiCad project, so nothing the board uses
is outside its repository.  On AllSpice, a relative URL takes the
board's own host and access:

```
git submodule add -b main ../kicadlib.git kicadlib
```

In the board's `sym-lib-table` and `fp-lib-table`, give each library by
its path from the KiCad project:

```
(lib (name "molex_microlock_plus")(type "KiCad")(uri "${KIPRJMOD}/kicadlib/symbols/molex_microlock_plus.kicad_sym")(options "")(descr ""))
(lib (name "molex_microlock_plus")(type "KiCad")(uri "${KIPRJMOD}/kicadlib/footprints/molex_microlock_plus.pretty")(options "")(descr ""))
```

A footprint names its model by its path from the footprint's own
library directory, `../../3dmodels/NAME.3dshapes/PART.stp`, which KiCad
resolves through the board's `fp-lib-table`: a board needs no path
variable for the models.  That path stays inside this repository, and
so inside the board's.
