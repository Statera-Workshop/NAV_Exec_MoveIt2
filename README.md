# NAV_Exec_MoveIt2

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `integration (not a classified function)` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | simulated 6-joint arm among spheres |
| Verdict | **pass** - above the straight joint-space line, all plans valid |
| Metric | valid plan rate = **1.0** (reference: chance / trivial baseline = 0.7167) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

MoveIt 2 (Coleman et al. 2014), ROS 2 Humble packages, move_group with the OMPL pipeline; 60 problems, 0 plans rejected by the re-check, error codes of the rest {}, median time 0.017 s; 24 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ros_base.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ros_base.py --model moveit2
python - <<'EOF'
import json; print(json.load(open("runs/rosb_moveit2/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
