# KiCad libraries by charlieh0tel@

Personal KiCad symbol, footprint, and 3D model libraries, split out of
[ee_stuff](https://github.com/charlieh0tel/ee_stuff) with history.

| Library                | Symbols                         | Footprints                     |
|------------------------|---------------------------------|--------------------------------|
| `ch`                   | `ch.kicad_sym`                  | `ch.pretty`                    |
| `candlelight`          | `candlelight.kicad_sym`         | `candlelight.pretty`           |
| `molex_microlock_plus` | `molex_microlock_plus.kicad_sym`| `molex_microlock_plus.pretty`  |

3D models live in `3dmodels/`.

## Setup

1. Clone this repo anywhere.
2. In KiCad, *Preferences → Configure Paths*, add `CH_KICAD` pointing at
   the clone.
3. In *Preferences → Manage Symbol/Footprint Libraries* (Global), add each
   library with a URI like `${CH_KICAD}/ch.kicad_sym` and
   `${CH_KICAD}/ch.pretty`.

Footprints reference their 3D models as `${CH_KICAD}/3dmodels/...`, so the
variable must be set for the 3D viewer and STEP export to find them.

## Tools

- `junction.py`: generates evenly spaced radial lines (e.g. for star
  junction footprints). Run with `uv run --script junction.py --help`.
