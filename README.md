# Accelerometer Activity Dataset: Pattern Recognition Project

Human activity recognition from smartphone accelerometer data (50 Hz).
5 classes: sitting/standing (one class), walking, upstairs, downstairs, running.

## Files

| Phase | File | Content |
|---|---|---|
| 2 | `phase2_code.ipynb` | Cleans the raw recordings |
| 2 | `Datasheet.docx` | Describes the dataset and its known problems |
| 2 | `recordings.rar` | 505 cleaned recordings, one CSV each |
| 2 | `recordings.csv`, `removed_recordings.csv` | Kept and removed recordings |
| 3 | `phase3_code.ipynb` | Preprocessing and feature extraction, with plots |
| 3 | `features.csv` | 15,255 windows with 67 features each, not normalized |
| 3 | `feature_list.csv` | The 67 feature columns and what they mean |

## Run Phase 3

```
pip install numpy pandas scipy scikit-learn matplotlib jupyter
jupyter notebook phase3_code.ipynb
```

The notebook unpacks `recordings.rar` by itself on Windows. If that fails, unpack it by hand so that the `recordings` folder is next to the notebook.

## Use the features in Phase 4

- Train only on the columns in `feature_list.csv`. The other columns (`file`, `participant`, `activity`, `window`, `trimmed`, `has_gravity`) describe the window.
- Split by `participant`, never by random windows.
- Fit the z-score on the training people of each fold.
- In `sitting_standing`, only P002, P003 and P004 are almost still. The other 25 people move, and some seem to sit down and stand up repeatedly. See the notebook.
