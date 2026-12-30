# SCA1-WM Proposed Model

SCA1-WM models population-level transcriptomic states using biological programs, persistent cellular identity, conditioned latent dynamics and correlated count decoding. This package contains the executable proposed model, trained weights, protocol-specific numerical results and reproducibility tests.

## Architecture

| Module | Implementation |
|---|---|
| BPT | Gene identity and population statistics; GO-informed and unrestricted attention queries |
| HMSS | Persistent identity tokens, program tokens and complementary molecular tokens |
| BAM | Population, diagnosis/genotype, source time and signed-duration conditioning |
| CLWD | Shared bounded transition fields, positive retention and direct/recursive composition |
| MBOD | Gene-query observation decoding and correlated negative-binomial count generation |

The supplied implementation is a compact reconstruction of the manuscript method. Its dimensions, numerical integration and training settings are specified in `METHODS.md` and the checkpoint configurations. The original five-module checkpoint lineage was not established; numerical correspondence is therefore reported by named protocol rather than asserted from score similarity.

## Installation

Python 3.11 is the validated interpreter. Create a virtual environment and install the validated CPU dependencies:

```text
python -m venv .venv
.venv/Scripts/python -m pip install torch==2.5.1 --index-url https://download.pytorch.org/whl/cpu
.venv/Scripts/python -m pip install -r requirements-lock-cpu.txt
```

On Linux use `.venv/bin/python`. For CUDA execution, install a compatible PyTorch CUDA build before the other dependencies. Additional training in this study used PyTorch2.5.1+cu121 on an RTX 3060. `requirements.txt` provides the direct dependencies; the complete CPU environment is locked separately.

## Evaluate the supplied models

From the package directory:

```text
python -m pytest
python scripts/evaluate_package.py --run-id proposed_full_selected_s17 --species both
python scripts/evaluate_package.py --run-id proposed_full_selected_s17 --species both --task reconstruction
python scripts/recompute_distribution_metrics.py --run-id proposed_full_selected_s17
python scripts/export_numerical.py
```

The checkpoint evaluator uses the supplied population summaries and needs no raw nuclei. Conditional evaluation encodes training-source prototypes. The separate reconstruction task encodes held-out observed expression statistics and reconstructs those inputs. These tasks have distinct output directories and must not be treated as interchangeable.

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

## Evaluation protocols

| Task | Protocol |
|---|---|
| Mouse grouped evaluation | Training, validation and test animals separated within age/genotype strata |
| Omitted-age evaluation | `omit_5`, `omit_12`, `omit_18`, `omit_24`, `omit_30` |
| Forward prediction | `forward_24`, `forward_30`; future ages excluded from training |
| Ordered-age prediction | Twenty nonidentical ordered age pairs, training-source prototypes and held-out target animals |
| Human donor evaluation | `grouped`; four `nested_0` to `nested_3` outer donor folds with inner validation |
| Gene-panel sensitivity | Independent training-only gene selection at each executed panel size |
| Distribution evaluation | Correlated count generation, transport, moments, dependence and marginal likelihood |
| Reconstruction | Observed-input encode/decode evaluation with unchanged weights |

The human cohort is cross-sectional. Human action lengths and route horizons are computational quantities. Generated-label classification measures fidelity to the disclosed population/diagnosis conditions. Biological uncertainty uses animals or donors. The cohort was inspected in earlier project analyses; current evaluations are internal reanalysis.

## Numerical results

The fifteen numbered CSV, TSV and Markdown tables under `tables/` provide primary, population-specific, temporal, donor, gene-effect, pathway, network, generative, sensitivity and statistical results. `15_all_proposed_model_metrics.csv` consolidates computed values, reported-value annotations, protocol labels and source files. Undefined or unavailable values remain NA with explicit status. Each model-derived result is associated with a checkpoint and saved prediction artifact in `manifests/numerical_run_map.tsv`.

`configs/PRIMARY_SELECTION.json` records validation-based primary selection. The supplied primary checkpoint is selected by validation RNA error, with no manuscript value used in fitting or selection. Seed variation, training duration and panel sensitivity are reported as separate configurations.

`METRICS.md` defines the calculations. `VALIDATION.md` records the executed package checks. `DATA.md` describes inputs and biological grouping. The release contains generated samples and numerical sufficient statistics for distribution verification; it does not contain real individual-nucleus count matrices.

## Executed numerical coverage

The release contains 29 trained proposed-model checkpoints and 105809 calculated metric records. Protocol-specific source arrays and checkpoint associations are listed in the numerical run manifest. The reference comparison register contains 975 proposed-model entries; values without verified corresponding experiments remain unavailable.

## Selected-model numerical results

| species   | task                          |     RMSE |      MAE |   Pearson |   biological_units |
|:----------|:------------------------------|---------:|---------:|----------:|-------------------:|
| mouse     | Conditional prediction        | 0.196889 | 0.134165 |  0.956727 |                 10 |
| mouse     | Observed-input reconstruction | 0.22195  | 0.149038 |  0.94003  |                 10 |
| human     | Conditional prediction        | 0.371616 | 0.273448 |  0.820728 |                  4 |
| human     | Observed-input reconstruction | 0.396774 | 0.278165 |  0.737884 |                  4 |

Values are independently calculated from saved predictions under the stated tasks.
