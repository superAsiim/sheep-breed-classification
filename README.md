# Saudi Sheep Breed Classification

Deep learning course project (CCDS 412) that identifies a sheep's breed, **Ardi**, **Harri** or **Swakni**, from a single phone photo. It is meant to help buyers, farms and vets who otherwise rely on judging breed by eye.

**Author:** Asim Alharshni

## Results

| Model | Test accuracy | Errors (of 427) |
|---|---|---|
| Baseline CNN (from scratch) | 83.1% | 72 |
| Improvement 1: EfficientNetB0, frozen (transfer learning) | 97.4% | 11 |
| **Improvement 2: EfficientNetB0, top 40 layers fine-tuned** | **97.7%** | **10** |

The final model has about 4 M parameters, small enough to run on a phone. Grad-CAM and a background-removal test show that it mostly looks at the sheep, not the farm.

## Project milestones

| # | Milestone | Folder |
|---|---|---|
| 1 | Project proposal & dataset approval | [`milestone1_proposal`](milestone1_proposal) |
| 2 | Data collection & dataset analysis (the dataset) | [`milestone2_data_collection`](milestone2_data_collection) |
| 3 | Preprocessing & data preparation | [`milestone3_preprocessing`](milestone3_preprocessing) |
| 4 | Baseline model & initial results | [`milestone4_baseline`](milestone4_baseline) |
| 5 | Model improvement & comparative analysis | [`milestone5_improvement`](milestone5_improvement) |
| 6 | Final presentation | [`milestone6_presentation`](milestone6_presentation) |

Each milestone folder contains its report (PDF). Milestones 3 to 5 also include their Colab notebooks, and Milestones 4 and 5 include their figures.

## View the notebooks

If GitHub's preview doesn't load, open the notebooks in nbviewer:

- [Milestone 3: Preprocessing](https://nbviewer.org/github/superAsiim/sheep-breed-classification/blob/main/milestone3_preprocessing/Milestone3_Preprocessing.ipynb)
- [Milestone 4: Baseline](https://nbviewer.org/github/superAsiim/sheep-breed-classification/blob/main/milestone4_baseline/Milestone4_Baseline.ipynb)
- [Milestone 5: Improvement](https://nbviewer.org/github/superAsiim/sheep-breed-classification/blob/main/milestone5_improvement/Milestone5_Improvement.ipynb)

## Preprocessing

- Converted HEIC and WEBP images to JPEG.
- Made every image the same 224 × 224 frame with no black bars.
- Removed blurry and very small images, and near-duplicates.
- Split by photo session.
- Used class weights for Swakni.
- Applied augmentation: flips, rotation and zoom.

## Running

The notebooks were written for Google Colab with a T4 GPU and read data from Google Drive. Point the `DATA_DIR` and `OUT_DIR` paths at your own copy of `milestone2_data_collection/dataset`.
