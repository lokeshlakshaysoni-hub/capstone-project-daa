# Mini-Courier Planner

Capstone project for Design and Analysis of Algorithms.

## Setup

Python 3.10 or newer is required. Install the visualization dependencies:

```powershell
py -m pip install -r requirements.txt
```

## Run

Run the complete pipeline:

```powershell
py main.py
```

Run one phase:

```powershell
py main.py --phase 1
```

Phase numbers are 1 through 5. Use `--phase all` to run the complete pipeline.

Generate the saved reports and charts, including the Phase 5 final report:

```powershell
py generate_visualizations.py
```

The final report is saved as `outputs/phase5_final_report.txt`.

## Project Files

- `main.py` - Runs selected phases
- `phase1_design.py` - Problem design
- `phase2_sorting_knapsack.py` - Sorting and knapsack algorithms
- `phase3_graph_routing.py` - Dijkstra and route construction
- `phase4_performance.py` - Runtime benchmarks
- `phase5_report.py` - Final report
- `generate_visualizations.py` - Charts and text exports
- `data/` - Parcel and graph input files
- `outputs/` - Generated reports and charts
