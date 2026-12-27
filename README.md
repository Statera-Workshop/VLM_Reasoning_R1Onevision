# VLM_Reasoning_R1Onevision

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `semantics.visual_language_understanding` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | synthetic Sort-of-CLEVR scenes (100 x 2 questions) |
| Verdict | **pass** - stable, accuracy above chance |
| Metric | accuracy (synthetic Sort-of-CLEVR, 200 questions) = **0.65** (reference: chance / trivial baseline = 0.35) |
| Compute | 0.378 GPU-h on one RTX 4090, seed 777 |


## Notes

R1-Onevision 7B (Yang et al. 2025), reasoning model, up to 512 new tokens, first option word after </think> (whole reply when the tag is missing); weights Fancy-MLLM/R1-Onevision-7B; shape 0.890, relation 0.410; parsable replies 188/200; peak VRAM 15.5 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/vlminfer4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vlminfer4.py --model r1_onevision
python - <<'EOF'
import json; print(json.load(open("runs/vlm4_r1_onevision/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
