# kicad_libs

My KiCad 10 symbols, footprints, 3D models, and part datasheets.

| Library | What |
|---|---|
| `ch` | assorted parts |
| `candlelight` | from [candleLightFD](https://github.com/linux-automation/candleLightFD) |
| `molex_microlock_plus` | Molex Micro-Lock Plus connectors |

Each library is `symbols/NAME.kicad_sym`, `footprints/NAME.pretty/`, and
`3dmodels/NAME.3dshapes/`; datasheets are in `datasheets/VENDOR/`.
Models and datasheets are in Git LFS, so install `git-lfs` before cloning.

## Use

Set the KiCad path variable `CH_KICAD` to your clone and add the
libraries to the global tables:

```
(lib (name "ch")(type "KiCad")(uri "${CH_KICAD}/symbols/ch.kicad_sym")(options "")(descr ""))
(lib (name "ch")(type "KiCad")(uri "${CH_KICAD}/footprints/ch.pretty")(options "")(descr ""))
```

Or add it to a board's repo as a submodule and use
`${KIPRJMOD}/kicad_libs/...` in the project's tables.  Footprints find
their models by relative path, so models need no extra setup.

`tools/junction.py` generates radial line or polygon coordinates for the
RF junction footprints; run it with `-h`.
