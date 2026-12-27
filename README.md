# SSL_3D_PointBERT

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Unstable first-pass result:** the verdict uses seed 777, but only 1 of 5 seeds (777-781) pass. Treat this model as not reproduced yet; help is welcome.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR crops (1024 points) |
| Verdict | **pass** - converged, above the random-weight reference |
| Metric | linear probe balanced accuracy (5 KITTI object classes) = **0.9134** (reference: chance / trivial baseline = 0.8999) |
| Training loss, first 10 % → last 10 % | 3.01254 → 1.73618 |
| Compute | 0.535 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Notes

Point-BERT (Yu et al. 2022): discrete VAE tokeniser (first 20 % of the steps, 1024 codes; paper 8192), then masked patches (25-45 %) predict the codes. Workshop: no point-patch mixing, no MoCo term; 40000 steps, batch 128, 7569 train objects; peak VRAM 3.8 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ptssl_obj.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ptssl_obj.py --model point_bert
python - <<'EOF'
import json; print(json.load(open("runs/pt4_point_bert/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
