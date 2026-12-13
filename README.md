## Prototype Discriminative Channel-Periodicity Aware Framework for MI-EEG Decoding

This repository contains the code for the research on EEG decoding.

## Environment

Python 3.10+ and PyTorch 2.x. Install dependencies with:

```bash
pip install -r requirements.txt
```

## Datasets

- [BCIC-IV-2a](https://bnci-horizon-2020.eu/database/data-sets)
- [BCIC-IV-2b](https://bnci-horizon-2020.eu/database/data-sets)
- [BCIC-III-4a](https://www.bbci.de/competition/iii/)
- [WBCIC-SHU](https://plus.figshare.com/articles/dataset/Brain_Computer_Interface_Motor_Imagery-EEG_Dataset/22671172/3)

Download the raw data and place it under `datasets/` with the following layout:

```
datasets/
├── BCIC-IV-2a/       A01T.mat, A01E.mat, ..., A09T.mat, A09E.mat
├── BCIC-IV-2b/       B01T.mat, B01E.mat, ..., B09T.mat, B09E.mat
├── BCIC-III-4a/      data_set_IVa_<sub>_mat/100Hz/data_set_IVa_<sub>.mat, true_labels_<sub>.mat
└── WBCIC-SHU/        Sub-001/dataset1_processeddata_Sub-001_sess-<01|02|03>_task-MI_eeg.mat
```

| Dataset | Channels | Classes | Subjects |
| --- | --- | --- | --- |
| BCIC-IV-2a | 22 | 4 | 9 |
| BCIC-IV-2b | 3 | 2 | 9 |
| BCIC-III-4a | 3 | 2 | 5 |
| WBCIC-SHU | 58 | 2 | 52 |

All raw data copyrights belong to the original publishers and authors.

## Quick Start

```bash
# Run every dataset / mode listed in the config
python main.py --config configs/eegnet.yaml

# Run a single dataset and mode
python main.py --config configs/eegnet.yaml --dataset bcic_iv_2a --mode within

# Run on a specific device
python main.py --config configs/eegnet.yaml --device cuda
```

Optional flags: `--data-root` (default `./datasets`), `--base-dir` (default `./_runs_/`),
`--subjects`, `--seeds` (default `1 3 5 7 9`), `--split-seed` (default `42`).

## Project Structure

```
.
├── main.py                  # training / evaluation entry point
├── load_data.py             # dataset loaders and train/val/test splits
├── models/                  # model implementations
├── configs/                 # one YAML per model (arch + training settings)
├── datasets/                # raw datasets (download separately)
└── _runs_/                  # experiment outputs: exp<N>/ with logs, history, checkpoints, result txt
```

`main.py` runs every dataset and training mode (`within` / `cross`) present in the given config.

## Acknowledgement

We sincerely acknowledge the contributions of all open-source authors.
