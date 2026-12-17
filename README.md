# Feature Descriptors & Bag of Visual Words

Computer vision project developed for **Fundamentals of Artificial Vision** in the Bachelor in Artificial Intelligence at **Universitat Autònoma de Barcelona (UAB)**.

**Authors:** Marc Font · Guillem Fernandez

## Overview

This project studies classical computer vision descriptors and uses them for scene classification:

1. **Normalized color histograms** in RGB, HSV, LAB and YCrCb, including robustness to salt-and-pepper noise and histogram similarity analysis.
2. **Local feature descriptors**: SIFT and ORB benchmarked for keypoint count, runtime and robustness to rotation, scaling and noise; SURF is discussed theoretically because it is not available in standard OpenCV wheels.
3. **Bag of Visual Words (BoVW)** scene classification: SIFT descriptors are clustered with K-Means into a visual vocabulary, quantized into histograms, L2-normalized, standardized and classified with an RBF SVM.

## Key results

- **95.0% test accuracy** (38/40) on the aquarium vs. desert BoVW classification task, with 0.95 precision, recall and F1-score for both classes.
- Best vocabulary size in the study: **K = 50** visual words.
- L2 normalization + standardization improved test accuracy from 90.0% with raw counts to 95.0%.
- ORB was roughly **7-9x faster** than SIFT on the benchmark images, while SIFT was far more robust to 2x upscaling: 72.6% keypoint retention vs. 24.1% for ORB.
- HSV histograms were much more robust than RGB under illumination changes and noise.

![BoVW confusion matrix](figures/fig14_bovw_confusion_matrix.png)

![SIFT vs ORB keypoints](figures/fig07_sift_vs_orb_keypoints.png)

## Repository structure

```text
.
├── Project4.ipynb          # Executed notebook with the full implementation and analysis
├── figures/                # Generated figures used in the report
├── images/
│   ├── cat.jpeg
│   └── dataset_histograms/ # Small images used in the histogram experiments
├── requirements.txt
└── README.md
```

The BoVW image dataset is not redistributed in this repository. To rerun that section, place the dataset under `images/dataset_bovw/` with `train/` and `test/` folders containing one subfolder per class (`aquarium`, `desert`, and any additional classes used in the notebook).

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Project4.ipynb
```

Run the notebook cells in order. The BoVW section expects the dataset layout described above.

## Tech stack

Python · OpenCV · NumPy · pandas · Matplotlib · Seaborn · scikit-learn · Jupyter
