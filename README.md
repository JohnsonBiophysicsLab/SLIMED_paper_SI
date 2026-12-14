# SLIMED_paper_SI

Supporting material for the SLIMED paper: the notebooks, packed simulation results and figures behind the
analyses. Each analysis has its own folder with the same layout:

```
<analysis>/
├── <analysis>.ipynb   notebook that regenerates every figure of the analysis
├── data/              packed simulation results the notebook reads (<run>.npz), each with the
│                      SLIMED input file of its run (<run>.params)
└── figures/           the figures the notebook writes
```

## Contents

| folder | what it shows |
|---|---|
| [`fluctuation_evaluation/`](fluctuation_evaluation/) | Thermal fluctuations of a flat membrane against theory: the height spectrum ⟨\|h_q\|²⟩ (spatial) and the relaxation rate Γ(q) of the height modes (temporal), without and with area stretching. |

### `fluctuation_evaluation/`

```
fluctuation_evaluation/
├── fluctuation_evaluation.ipynb
├── data/
│   ├── no_stretching.npz        box area free at zero tension (panel A)
│   ├── no_stretching.params
│   ├── with_stretching.npz      box area fixed (panel B)
│   └── with_stretching.params
└── figures/
    ├── spatial_fluctuations.png
    └── temporal_fluctuations.png
```

Each `.npz` holds the membrane height field of one run (`heights_nm[frame, iy, ix]`) and the parameters the
notebook needs. The `.params` beside it is the exact SLIMED input file of that run, to rerun the simulation;
the notebook does not read it.

## Regenerating the figures

The notebooks need only `numpy` and `matplotlib` (Arial is used if installed). Open a notebook from its own
folder and run every cell (`Kernel → Restart & Run All`); the figures are rewritten in `figures/` as PNG and PDF.
