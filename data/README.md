# Dataset

The pictures used to train Percepta are **not stored in this repo**, because they take up about 420 MB. This page explains how they were organised so you can rebuild the same setup.

> **ELI5:** To teach the model what stairs look like, you show it lots of pictures of stairs in a folder called `stairs`. Same for potholes, doors and so on. The folder name is the answer the model learns.

## Folder layout

`model.ipynb` and `main.py` read pictures with Keras's `image_dataset_from_directory`. It treats each folder name as a label:

```
data/dataset/
├── train/          # pictures the model learns from
│   ├── chair/
│   ├── door/
│   ├── ...
│   └── table/
└── test/           # pictures kept back for the final quiz
    ├── chair/
    └── ...
```

```mermaid
flowchart LR
    T["train/ (5,110 pictures)"] --> S{"80 / 20 split"}
    S -- "80%" --> L["4,088 used for training"]
    S -- "20%" --> X["1,022 set aside, not used"]
    Q["test/ (410 pictures)"] --> E["Final score"]
```

## How many pictures per group

```mermaid
xychart-beta
    title "Training pictures per group"
    x-axis ["slippery hole", "pothole", "stairs", "chair", "obstacle", "no hazard", "door", "fence", "garbage bin", "table", "plant"]
    y-axis "Pictures" 0 --> 2000
    bar [1957, 971, 444, 383, 332, 240, 191, 167, 158, 152, 115]
```

| Group | Train | Test |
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

The groups are very uneven. "Slippery hole" alone is about 38% of the training pictures, so the model sees it far more than anything else.

## Getting the pictures

The team collected the pictures from public sources during the hackathon. Going by their file names, some came from Roboflow Universe.

The full set is still in this repo's history. To copy it back into your working folder:

```bash
git checkout 88009d0 -- data/dataset
git restore --staged data/dataset   # keeps it out of your next commit
```
