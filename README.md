# Liver CT Analysis with Classical Image Processing

An early learning project: it segments bright regions in liver CT slices with
classical image processing, measures them, and passes the measurements to XGBoost.

> **This does not detect cancer.** The benign and malignant labels are randomly
> generated to demonstrate the code, so the predictions and confidence scores
> have no medical meaning. For the research version, see
> [the U-Net and XGBoost pipeline](https://github.com/Khurram32/Liver-Cancer-Detection-and-Analysis-using-Unet-2D-and-XGboost).

## How it works

1. **Load:** read CT volumes (NIfTI) and keep the slices whose mask is not empty.
2. **Segment:** Gaussian blur, Otsu threshold and morphology, then keep the largest region. No neural network is used.
3. **Measure:** 10 shape, intensity and texture features per region.
4. **Classify:** train XGBoost on random placeholder labels.
5. **Show:** plot feature importance and one sample prediction.

The accuracy it prints is measured on its own training data and random labels.

## Run it

```bash
git clone https://github.com/Khurram32/Liver-Cancer-Detection-and-Analysis-using-basic-algos.git
cd Liver-Cancer-Detection-and-Analysis-using-basic-algos
pip install -r requirements.txt
```

Download the [liver tumor segmentation dataset](https://www.kaggle.com/datasets/andrewmvd/liver-tumor-segmentation) and arrange it like this:

```text
Dataset/
├── volumes/         volume-0.nii, volume-1.nii, ...
└── segmentations/   segmentation-0.nii, segmentation-1.nii, ...
```

Then run:

```bash
python livercancer.py
```

## License

© Khurram Izhar 2025. All Rights Reserved.
This code is available for viewing and educational purposes only. Redistribution, modification, or commercial use is prohibited without explicit permission.
