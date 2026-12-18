# CAP-CP KBS anonymous artifact bundle

This repository hosts the anonymous reproducibility bundle accompanying the manuscript **"Marginal Coverage and Tail Risk under LLM Configuration Shift"**.

## Contents

`release_anonymous.zip` contains the CAP-CP implementation, complete pytest suite, frozen evaluation artifacts, C1/C2 prediction sets, result tables, figure/table generators, and the anonymous TMLR manuscript source and PDF.

## Integrity

- ZIP SHA-256: `7ef32c3ae655e4633dbc7eb3354cac4d46c1a56406fad1638164817eb9fbf877`
- Archive bytes: 32256688
- Tests in the bundle: 153
- CPU-only reanalysis; no model weights or GPU required

## Reproduce

```bash
python -m pip install -r requirements.txt
python -m pip install -e . --no-deps
python -m pytest tests -q
bash paper/scripts/build_v2_paper.sh
```

The bundle is anonymized for review. Direct identity, local paths, internal approval records, budgets, staffing records, and cluster-job metadata are excluded.
