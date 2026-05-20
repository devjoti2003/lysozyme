# Lysozyme Conformational Dynamics and Simulation Project

A computational biochemistry project dedicated to studying the structural stability, conformational changes, and simulation profiles of the Lysozyme enzyme under varying environmental conditions.

## 📂 Project Structure

* **`data/`** - Contains raw and processed experimental/structural inputs.
  * `input/` - Structural PDB files, topology parameters, and configuration inputs.
  * `output/` - Initial processed coordinate files and minimized structures.
* **`scripts/`** - Automation scripts (Bash/Python) used for data parsing and trajectory analysis.
* **`simulations/`** - Molecular dynamics simulation logs, production runs, and trajectory checkpoints.
* **`results/`** - Final analyzed data, plots, RMSD/RMSF graphs, and statistical outcomes.

## 🛠️ Software & Tools Used
* **GROMACS / NAMD** (or your specific MD engine)
* **VMD / PyMOL** (for structural visualization)
* **Python** (MDAnalysis, NumPy, Matplotlib)

## 🚀 Quick Start
To replicate the processing steps or run the analysis scripts:
1. Place the starting structural coordinate files in `data/input/`.
2. Execute the primary analysis pipeline located in the `scripts/` directory.