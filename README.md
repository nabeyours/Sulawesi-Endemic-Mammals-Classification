# Morphological Similarity and Misclassification in Deep Learning Classification of Six Endemic Sulawesi Mammals

Final project for the Statistical Machine Learning course (Class C, Group 7), Department of Statistics, Institut Teknologi Sepuluh Nopember (ITS), 2026.

**Lecturer:** Muhamad Syukron

**Authors:**
| Name | NRP |
|---|---|
| Nadia Shafa Rizki Meitaputri | 5003241080 |
| Nabila Syahrani | 5003241161 |
| Agnita Safitri | 5003241179 |
| Natalie Syalomita Br Manjorang | 5003241182 |

## Overview
This study tests whether morphological similarity between species predicts which species pairs a deep learning classifier confuses. ConvNeXt V2-Tiny, DINOv3 ViT-S/16, and MobileNetV4-Conv-Medium were fine-tuned on 493 images of six endemic Sulawesi mammals, with ResNet-50 and zero-shot BioCLIP 2 as baselines. The models were evaluated with stratified group 5-fold cross-validation (grouped by photographer), so every image was tested exactly once.

Species: lowland anoa (*Bubalus depressicornis*), Sulawesi babirusa (*Babyrousa celebensis*), bear cuscus (*Ailurops ursinus*), Celebes crested macaque (*Macaca nigra*), Celebes dwarf squirrel (*Prosciurillus murinus*), and Gursky's spectral tarsier (*Tarsius spectrumgurskyae*).

## Repository contents
| File | Description |
|---|---|
| `FP_SML_SULAWESI_MAMMALS_KELOMPOK_7.ipynb` | Full Colab notebook with outputs: data loading, 5-fold split, training, BioCLIP 2 zero-shot, RQ1–RQ3 analyses, Grad-CAM, and figures |
| `image_metadata.xlsx` | Metadata for all 493 images (Sheet5): file name, species, source URL, license, photographer |
| `split_fold0.csv` – `split_fold4.csv` | Train/validation/test assignment of every image for each fold |
| `RESULTS.zip` | Summary results (overall metrics, McNemar tests, per-class F1, confusion matrices, pairwise error rates, Mantel and sensitivity tests, Grad-CAM quantification) and Fig. 1–3 |
| `requirements.txt` | Python packages and versions |

## Dataset
The image files are not redistributed because each image keeps the license of its original source. All images can be retrieved from the source URLs in `image_metadata.xlsx`. To rerun the notebook, place the images in one Google Drive folder with one subfolder per species:

```
DATASET SPESIES MAMALIA ENDEMIK SULAWESI/
├── Anoa Dataran Rendah/
├── Babirusa/
├── Kuskus Beruang/
├── Monyet Yaki/
├── Tarsius spectrumgurskyae/
└── Tupai Kerdil/
```

## How to run
1. Open the notebook in Google Colab and select a GPU runtime (Tesla T4 was used).
2. Set `DRIVE_DIR` to the dataset folder in your Google Drive.
3. Run all cells in order. The split files, predictions, checkpoints, and summary tables are saved to `splits_5fold/` and `results_5fold/` inside `DRIVE_DIR`.

Total training time was about 0.85 GPU-hours, including the learning-rate search.

## Main results
| Model | Accuracy | Macro-F1 |
|---|---|---|
| ConvNeXt V2-Tiny | 0.953 ± 0.011 | 0.945 ± 0.014 |
| DINOv3 ViT-S/16 | 0.918 ± 0.014 | 0.901 ± 0.016 |
| MobileNetV4-Conv-Medium | 0.851 ± 0.050 | 0.827 ± 0.056 |
| ResNet-50 (baseline) | 0.923 ± 0.033 | 0.905 ± 0.039 |
| BioCLIP 2 zero-shot (reference) | 0.960 ± 0.025 | 0.953 ± 0.028 |

Morphological similarity was positively correlated with misclassification rates across 15 species pairs for all three main architectures (Spearman ρ = 0.650–0.766, exact Mantel test, Holm-adjusted p = 0.004–0.006).
