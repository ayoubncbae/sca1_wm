# SCA1-WM Proposed Model

This repository provides the preliminary research implementation of SCA1-WM, including its core architectural components, data preparation, model training, and evaluation procedures.

The codebase is currently undergoing further consolidation, documentation, and reproducibility testing to improve usability, computational compatibility, and accessibility for independent researchers. A finalized, publication-ready release, including standardized experimental configurations, comprehensive documentation, and reproducibility scripts, is planned for release in this repository during the manuscript revision process.

The current implementation is provided to facilitate methodological transparency and technical assessment during peer review.

## Architecture

| Module | Implementation |
|---|---|
| BPT | Gene identity and population statistics; GO-informed and unrestricted attention queries |
| HMSS | Persistent identity tokens, program tokens and complementary molecular tokens |
| BAM | Population, diagnosis/genotype, source time and signed-duration conditioning |
| CLWD | Shared bounded transition fields, positive retention and direct/recursive composition |
| MBOD | Gene-query observation decoding and correlated negative-binomial count generation |

 

## Installation

Python 3.11 is the validated interpreter. Create a virtual environment and install the validated CPU dependencies:

```text
python -m venv .venv
.venv/Scripts/python -m pip install torch==2.5.1 --index-url https://download.pytorch.org/whl/cpu
.venv/Scripts/python -m pip install -r requirements-lock-cpu.txt
```

On Linux use `.venv/bin/python`. For CUDA execution, install a compatible PyTorch CUDA build before the other dependencies. Additional training in this study used PyTorch2.5.1+cu121 on an RTX 3060. `requirements.txt` provides the direct dependencies; the complete CPU environment is locked separately.


 
## Prepare data and train

Place the accession GSE246183 count files, Table S1 and species GO annotation files under a configurable data root as described in `DATA.md`.

```text
python scripts/run.py --mode prepare --data-root "DATA ROOT" --species both
python scripts/run.py --mode smoke --data-root "DATA ROOT" --species both
python scripts/run.py --mode train --data-root "DATA ROOT" --species both --run-id proposed_full_editor_s17 --epochs 120 --seed 17 --split-seed 17 --budget-hours 2
python scripts/run.py --mode evaluate --data-root "DATA ROOT" --species both --run-id proposed_full_editor_s17
```

Windows PowerShell:

```powershell
.
eproduce_all.ps1 -Mode smoke -DataRoot 'DATA ROOT' -Species both
.
eproduce_all.ps1 -Mode train -DataRoot 'DATA ROOT' -RunId proposed_full_editor_s17 -Epochs 120 -BudgetHours 2
```

Linux:

```text
sh reproduce_all.sh --mode smoke --data-root '/path/to/data' --species both
```

Use `--resume` for an interrupted local fit with its retained optimizer/RNG state. Evaluated runs are immutable; additional training requires a separate run ID. Intermediate optimizer files are not part of this release. `--batch` and `--width` configure memory use and model size; gene-query decoding is chunked and larger count-expectation calculations use checkpointing.
 
