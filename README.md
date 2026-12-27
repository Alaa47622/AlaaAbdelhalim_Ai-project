# Gastrointestinal Disease Detection with Transfer Learning

Classifying endoscopy images from **Kvasir v1** into 8 classes with MobileNetV2 and EfficientNetB0.

**Author:** Alaa Abdelhalim Khamis · **ID:** 231015225 · **Group:** 5

## Files
- [Notebook](kvasir_Project%20(3).ipynb)
- [Report](The%20report_Alaa.pdf)
- [Results](results-20261227T214220Z-1-001/results)

## Highlights
- **91.63% test accuracy** with deeper fine-tuning of MobileNetV2 (up from 88.25%)
- 3-fold cross-validation over batch size, learning rate, early stopping and epochs
- Image-cleaning experiment (black borders and green scope box)

## Dataset
4,000 images, 500 per class. After removing exact duplicates: 3,196 training and 800 test images.

| Group | Classes |
|---|---|
| Anatomical landmarks | normal-cecum, normal-pylorus, normal-z-line |
| Pathological findings | esophagitis, polyps, ulcerative-colitis |
| Polyp removal | dyed-lifted-polyps, dyed-resection-margins |

The dataset is not included. Source: [Pogorelov et al., ACM MMSys 2017](https://doi.org/10.1145/3083187.3083212).

## Method
- ImageNet-pretrained backbone, global average pooling, dropout 0.3, softmax
- Augmentation: flips, rotation, zoom
- The head is trained first, then the last 30 backbone layers are fine-tuned
- Improvement: last 100 layers, up to 10 epochs, higher fine-tuning learning rate

## Results (test set)
| Model | Parameters | Accuracy | Macro F1 |
|---|---|---|---|
| MobileNetV2 | 2,268,232 | 88.25% | 88.21% |
| EfficientNetB0 | 4,059,819 | 90.25% | 90.26% |
| **MobileNetV2, deeper fine-tuning** | 2,268,232 | **91.63%** | **91.61%** |

## Findings
- A learning rate of 0.001 was far better than 0.0001 in the epochs tested.
- Batch size 32 was about one point better than 64.
- Image cleaning did not improve cross-validation accuracy.
- Esophagitis is still often confused with the normal z-line.

## How to run
1. Put `kvasir-v1.zip` in the top level of My Drive.
2. Open the notebook in Google Colab and select a GPU runtime.
3. Choose **Runtime > Run all** and allow Drive access.

## Limitations
The train/test split is by image, not by patient, and no external dataset was tested. This is coursework, not a tool for medical diagnosis.
