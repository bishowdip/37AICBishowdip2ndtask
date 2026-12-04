# Connect Four — adversarial search

Play Red against a depth-limited Yellow agent on a 6 × 7 board. The [executed notebook](Connect_Four.ipynb) includes the game, heuristic, alpha-beta implementation, tactical checks, and measured answers to Q1 and Q2.

## Installation

With Python 3.11 or 3.12 installed, run these commands in the repository root.

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab Connect_Four.ipynb
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`.

## Running and playing

Select the environment's Python kernel and choose **Kernel → Restart Kernel and Run All Cells**. The saved outputs can also be read in a static preview. Use a running Jupyter kernel to play.

In the last cell, click a column numbered 0–6. Red drops first and Yellow replies automatically. Connect four discs horizontally, vertically, or diagonally to win. Select **New game** to reset.

## Reproducing the experiments

Q1 compares both algorithms at depth 5 from the same center opening, checks score and move equality, and reports the percentage of nodes skipped. Q2 measures three alpha-beta searches per depth and selects a playing depth using median response time. Timings and the selected depth depend on the machine.

Adapted from [Albert Maharjan’s course starter](https://gist.github.com/albertmaharjan94/1cb53683a9657a6d1dc2c10b04ca867c).
