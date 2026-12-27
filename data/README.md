# Dataset

The image dataset is not stored in this repository (it is about 420 MB). Earlier commits included it, but it has been removed from the working tree to keep the repo light.

## Expected layout

`model.ipynb` and `main.py` load images with `tf.keras.preprocessing.image_dataset_from_directory`, so each class is a folder:

```
data/dataset/
├── train/
│   ├── chair/
│   ├── door/
│   ├── ...
│   └── table/
└── test/
    ├── chair/
    └── ...
```

## Classes and counts (as used for the hackathon)

| Class | Train | Test |
|---|---:|---:|
| chair | 383 | 24 |
| door | 191 | 51 |
| fence | 167 | 12 |
| garbage_bin | 158 | 17 |
| no_hazard | 240 | 19 |
| obstacle | 332 | 91 |
| plant | 115 | 24 |
| pothole | 971 | 35 |
| slippery_hole | 1,957 | 43 |
| stairs | 444 | 61 |
| table | 152 | 33 |
| **Total** | **5,110** | **410** |

The notebook trains on an 80% subset of `train/` (4,088 images). The classes are heavily imbalanced: `slippery_hole` alone is about 38% of the training set.

## Getting the data

The images were collected by the team from public sources during the hackathon (some are Roboflow Universe exports, going by their file names). To reproduce the run, check out the original dataset commit and copy the folder out:

```bash
git checkout 88009d0 -- data/dataset
git restore --staged data/dataset   # keep it out of the next commit
```
