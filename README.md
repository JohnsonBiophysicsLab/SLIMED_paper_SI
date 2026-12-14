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
| [`workflow_overview/`](workflow_overview/) | One-figure overview of the SLIMED workflow: the subdivision-limit-surface method, what is added to it (Brownian dynamics; edge flips), its validation against the theory of thermal fluctuations, and its application to high-curvature shapes. Figures only. |
| [`fluctuation_evaluation/`](fluctuation_evaluation/) | Thermal fluctuations of a flat membrane against theory: the height spectrum ⟨\|h_q\|²⟩ (spatial) and the relaxation rate Γ(q) of the height modes (temporal), without and with area stretching. |

### `workflow_overview/`

```
workflow_overview/
└── figures/
    ├── slimed_workflow.png      the overview figure
    ├── slimed_workflow.pdf      the same, as PDF
    └── panels/                  every picture of the overview on its own, numbered in reading order
        ├── 1_method_control_mesh.png
        ├── 1_method_limit_surface.png
        ├── 2_physics_brownian_dynamics.png
        ├── 3_numerics_edge_flip.png
        ├── 4_validation_spatial_fluctuations.png
        ├── 4_validation_temporal_fluctuations.png
        ├── 5_application_bud_048ms.png
        ├── 5_application_bud_144ms.png
        └── 5_application_bud_281ms.png
```

This folder holds figures only. The two validation panels are the run without area stretching of
[`fluctuation_evaluation/`](fluctuation_evaluation/), the modes the mesh resolves. The sheet under "Brownian
dynamics" is one frame of that run with its heights drawn 2.6 times enlarged; the control mesh and its limit
surface are an illustration. The three bud pictures are frames of one simulation of a protein lattice assembling
on a membrane, at 48, 144 and 281 ms, and share one scale (4.96 pixels per nm).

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
