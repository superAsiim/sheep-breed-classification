# Milestone 2: Data Collection & Dataset Analysis

This folder holds the project's data: images of three Saudi sheep breeds, **Ardi**, **Harri** and **Swakni**.

![Sample images](sample_images.jpg)

## How the data was collected

- Most photos were taken by the team with phone rear cameras at farms and markets, with the owners' permission.
- No flash, filters or digital zoom were used.
- Many different animals were photographed from side, front and 3/4 views.
- Extra images were gathered from online sources (files named `haraj_*` and similar) to increase variety.

## Raw collection

The raw collection had 3,343 images, reasonably balanced at 995 to 1,337 per class.

| Class | HEIC | JPG | WEBP | Total |
|---|---|---|---|---|
| Ardi | 222 | 723 | 50 | 995 |
| Harri | 1,337 | 0 | 0 | 1,337 |
| Swakni | 429 | 582 | 0 | 1,011 |
| **Total** | 1,988 | 1,305 | 50 | **3,343** |

### What we found in the raw data

| Finding | Detail |
|---|---|
| Mixed formats | 59% of the files were HEIC, which TensorFlow can't read directly. |
| Different shapes | Most images were 3:4 portrait, but many were 9:16 or landscape. |
| Built-in borders and overlays | Some images had black borders, and some had a logo in the corner. |
| Near-duplicates | Photos of the same animal from the same session were nearly identical. |

These issues are handled in [Milestone 3](../milestone3_preprocessing).

## Final dataset (`dataset/`)

After cleaning, the dataset has **2,794 JPEG images at 224 × 224**. It is split by photo session, so the same animal never appears in both training and test.

![Class distribution](class_distribution.png)

| Class | Train | Val | Test | Total |
|---|---|---|---|---|
| Ardi | 673 | 124 | 169 | 966 |
| Harri | 745 | 206 | 173 | 1,124 |
| Swakni | 521 | 98 | 85 | 704 |
| **Total** | **1,939** | **428** | **427** | **2,794** |

```
dataset/
  train/{Ardi,Harri,Swakni}/
  val/{Ardi,Harri,Swakni}/
  test/{Ardi,Harri,Swakni}/
```
