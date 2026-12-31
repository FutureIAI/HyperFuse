# HyperFuse

Reference implementation of HyperFuse: direction-weighted colour-matched defect synthesis for FPC/PCB micro-defect detection.

## 1. Requirements

Python 3.10 or newer is required.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 2. Set the data paths

```bash
export HF_IMAGES=/path/to/package/images
export HF_ANN=/path/to/data_raw/Annotations
export HF_FREEZE=/path/to/data_raw/final_dataset_manifest.csv
export HF_OUT=/path/to/workdir
```

- `HF_IMAGES`: directory of whole-board JPG images.
- `HF_ANN`: directory of VOC XML annotations; each XML file shares the image file name.
- `HF_FREEZE`: dataset manifest file.
- `HF_OUT`: output directory for all artefacts; defaults to `./_work`.

The manifest must contain at least the following fields:

- `image_path`: image path;
- `final_status`: set to `include` for retained samples;
- `source_group`: board-group ID, e.g. `BOARD_20001`;
- `obj_override`: optional.

## 3. Self-check

Run these before any experiment:

```bash
python experiments/check_config.py --yaml configs/paper.yaml
python -c "from hyperfuse.data_align import prepare; r,s=prepare(write_labels=False); print(len(r), s)"
```

If `n_images=0`, check the data paths, the manifest path, and whether image and annotation file names match.

## 4. Run the experiments

Run the whole pipeline:

```bash
bash experiments/run_all.sh all
```

Or run it stage by stage:

```bash
bash experiments/run_all.sh check      # 0. config self-check
bash experiments/run_all.sh windows    # 1. real windows (all folds)
bash experiments/run_all.sh synth A    # 2. synthetic candidates for fold A
bash experiments/run_all.sh screen A   # 3. quantile + quota screening
bash experiments/run_all.sh dataset A  # 4. assemble training sets
bash experiments/run_all.sh train A    # 5. train (3 seeds)
bash experiments/run_all.sh eval A     # 6. full-board evaluation
bash experiments/run_all.sh tables     # 7. aggregate tables
```

`A` denotes Fold A; replace it with `B`, `C` or `D` for the other folds.

## 5. Background run

```bash
export WORKERS=6
export DEVICE=0
nohup bash experiments/run_all.sh all > run_all.log 2>&1 &
```

Follow the log with:

```bash
tail -f run_all.log
```
