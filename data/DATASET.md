# Dataset Information

This directory contains the question annotations and scan split files used in the PointQA implementation.

## Included Files

| File | Description |
|---|---|
| `CLEVR3D-REAL.json` | Question and answer annotations |
| `train_scans.txt` | Training scan identifiers |
| `validation_scans.txt` | Validation scan identifiers |

## Preprocessed 3RScan Data

PointQA uses preprocessed 3RScan point cloud data.

The scan identifiers follow the original [3RScan dataset](https://github.com/WaldJohannaU/3RScan).

The preprocessed 3RScan data (`3rscan.pkl`) is not included in this repository because of its large file size.

For instructions on downloading the preprocessed 3RScan data, please refer to the original [CLEVR3D GitHub repository](https://github.com/yanx27/CLEVR3D).

## Data Preparation

After downloading the preprocessed 3RScan data:

1. Place the `3rscan.pkl` file in the appropriate local directory.
2. Update the dataset path in the PointQA notebook according to your local environment.
3. Ensure that all annotation and scan split files are available before running the implementation.

## Acknowledgements

The dataset preparation and preprocessed data information are based on the original CLEVR3D implementation and the 3RScan dataset.

- [CLEVR3D GitHub Repository](https://github.com/yanx27/CLEVR3D)
- [3RScan Dataset](https://github.com/WaldJohannaU/3RScan)
