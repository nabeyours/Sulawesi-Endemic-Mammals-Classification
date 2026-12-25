# Morphological Similarity and Misclassification in Deep Learning Classification of Six Endemic Sulawesi Mammals

Final project for Statistical Machine Learning (Class C, Group 7), Department of Statistics, ITS, 2026. Lecturer: Muhamad Syukron.

Group members: Nadia Shafa Rizki Meitaputri (5003241080), Nabila Syahrani (5003241161), Agnita Safitri (5003241179), Natalie Syalomita Br Manjorang (5003241182).

We fine-tuned ConvNeXt V2-Tiny, DINOv3 ViT-S/16 and MobileNetV4-Conv-Medium on 493 photos of six endemic Sulawesi mammals, with ResNet-50 and zero-shot BioCLIP 2 as baselines, and checked whether species that look more alike are also confused more often. All models were evaluated with stratified group 5-fold cross-validation (grouped by photographer), so each image is tested once.

## Files

| File | Contents |
|---|---|
| `FP_SML_SULAWESI_MAMMALS_KELOMPOK_7.ipynb` | Colab notebook with all code and outputs |
| `Morphological Similarity and Misclassification_Paper Final Project SML Kelompok 7.pdf` | Paper |
| `image_metadata.xlsx` | File name, species, source URL, photographer and license for each image (Sheet5) |
| `split_fold0.csv` to `split_fold4.csv` | Train, validation and test assignment for each fold |
| `RESULTS.zip` | `summary/` folder with result tables (.csv) and Fig. 1 to 3 |
| `requirements.txt` | Python packages |
| `LICENSE` | MIT License for the code |

## Data

The images are not included in this repository. They were collected from iNaturalist, Wikimedia Commons, GBIF, Flickr, EOL and Google Images, and only images under Creative Commons licenses or in the public domain were kept. Each image keeps its original license, which is listed in `image_metadata.xlsx` together with its source URL.

## How to run

The notebook was written for Google Colab with a GPU runtime.

1. Download the images from the URLs in `image_metadata.xlsx` and put them in one Google Drive folder, with one subfolder per species: Anoa Dataran Rendah, Babirusa, Kuskus Beruang, Monyet Yaki, Tarsius spectrumgurskyae and Tupai Kerdil.
2. Open the notebook in Colab and change `DRIVE_DIR` to that folder.
3. Run the cells from top to bottom. Later cells use variables and files from earlier ones.

Splits, predictions, checkpoints and result tables are saved to `splits_5fold/` and `results_5fold/` inside `DRIVE_DIR`.

## Where each result comes from

| Paper item | Notebook section | File in `RESULTS.zip` (`summary/` folder) |
|---|---|---|
| Table VI, VII, D.I, D.II | RQ1 | `table_overall.csv`, `table_per_class_f1.csv`, `table_mcnemar.csv`, `metrics_per_fold.csv` |
| Table VIII, IX, D.III, D.IV | RQ2 & RQ3 | `pair_errors.csv`, `rq3_mantel.csv`, `rq3_sensitivity.csv`, `rq3_partial_mantel.csv` |
| Fig. 2 | Grad-CAM (Fig. 3) & Confusion Matrix (Fig. 2) | `Fig2_confusion_matrices.png`, `cm_*.csv` |
| Fig. 3 and Grad-CAM numbers (Section IV-G) | Grad-CAM (Fig. 3) & Confusion Matrix (Fig. 2) | `Fig3_gradcam.png`, `gradcam_in_box.csv` |

Fig. 1 was drawn separately and is not produced by the notebook.

## Settings

| Setting | Value |
|---|---|
| Fold split seed | 42 |
| Training seeds | 0 to 4 (one per fold) |
| Learning rate grid | 3e-4, 1e-4, 3e-5, 1e-5 (linear probe: 3e-3, 1e-3, 3e-4), chosen on fold 0 |
| Bootstrap resamples | 1,000 |
| Hardware | Google Colab, NVIDIA Tesla T4 |
| Training time | about 0.85 GPU-hours, including the learning rate search |

Results may differ slightly across hardware and library versions.
