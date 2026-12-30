# Full-Face vs. Region-Based Face Identification Under Mask and Eyewear Occlusion

Empirical biometric recognition study comparing full-face and landmark-cropped partial-face identification under synthetic surgical-mask and sunglasses occlusion.

## Pipeline

1. **Face Detection:** OpenCV's ResNet-10 Single Shot Multibox Detector (`res10_300x300_ssd_iter_140000_fp16.caffemodel`) extracts tight grayscale face crops.
2. **Landmark & Region Extraction:** Dlib's 68-point shape predictor (`shape_predictor_68_face_landmarks.dat`, trained on iBUG 300-W) isolates periocular (left/right eye with 5% spatial padding), nasal, and oral subregions.
3. **Open-Set LBPH Identification:** Local Binary Patterns Histograms (`cv2.face.LBPHFaceRecognizer_create`) are tuned via 50-trial random hyperparameter search (`radius`, `neighbors`, `grid_x`, `grid_y`) and validation threshold sweeps to balance **False Acceptance Rate (FAR)** and **False Rejection Rate (FRR)** against unknown probe identities.

## Datasets

- **[Aberdeen 2D Face Set](http://pics.stir.ac.uk/2D_face_sets.htm)** *(Kumar & Shanmugavadivu, 2018)* — 687 color images across 90 individuals with varying lighting and expression, split disjointly into `gallery` (clean enrollment templates), `validation`, and `test` partitions (including un-enrolled impostor identities).
- **[CelebA](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html)** *(Liu et al., 2015)* — supplementary landmark/part detection verification.

---

## Experimental Results

### 1. Clean (Non-Occluded) Probe Identification

| Approach | Tuned LBPH `(r, n, gx, gy, threshold)` | Overall Error (OE) | FAR | FRR |
| :--- | :---: | :---: | :---: | :---: |
| **Full-Face LBPH** | `(8, 11, 2, 7, t=28)` | **0.14** | **0.12** | **0.15** |
| **Partial-Face LBPH** *(min-distance region fusion)* | `(5, 5, 5, 9, t=71)` | 0.17 | 0.29 | **0.15** |

### 2. Occluded Probe Identification (Clean Gallery → Occluded Probe)

| Approach & Occlusion Condition | Overall Error (OE) | FAR | FRR |
| :--- | :---: | :---: | :---: |
| **Full-Face LBPH** *(Mask + Eyeglasses combined)* | 0.48 | 0.47 | 0.49 |
| **Partial-Face LBPH — Lower-Face Mask** | **0.28** | 0.33 | **0.27** |
| **Partial-Face LBPH — Opaque Eyeglasses (`alpha = 1.0`)** | 0.87 | 0.02 | 1.00 |

### Key Takeaways

- **Lower-face masks:** Matching solely on unoccluded upper-face landmarks cuts overall identification error by **20 percentage points** (`0.48 → 0.28`) relative to full-face LBPH, whose global grid histograms are corrupted by the masked lower half.
- **Periocular dominance & sunglasses reflectivity:** When opaque eyewear blocks both eyes (`alpha = 1.0`), partial-face FRR reaches `1.00` (`OE = 0.87`), confirming that eye/eyebrow texture carries almost all discriminative weight in local-histogram partial matching.
- **Semi-transparent eyewear sweep (`alpha` opacity from `0.0` to `1.0`):** Sweeping lens opacity reveals that partial-face error stays stable around `0.28–0.30` all the way up to `alpha = 0.90`, before degrading sharply once eye contours vanish above `alpha = 0.95`:

![Synthetic Eyewear Opacity Sweep](assets/eyeglasses_alpha_samples.png)

![Identification Error Across Eyewear Opacity Alpha](assets/eyeglasses_alpha_error.png)

---

## Repository Contents & Setup

| File | Role |
| :--- | :--- |
| [`Full Face Recognition.ipynb`](Full%20Face%20Recognition.ipynb) | Disjoint gallery/probe partitioning, synthetic occlusion generator, and full-face LBPH random/threshold search |
| [`Partial_Face_Recognition.ipynb`](Partial_Face_Recognition.ipynb) | 68-landmark part cropping, partial-face LBPH matching, eyewear opacity (`alpha`) sweep, and mask-size experiments |
| `requirements.txt` | Python dependencies (`opencv-contrib-python`, `dlib`, `numpy`, `pandas`, `matplotlib`) |

```bash
pip install -r requirements.txt
```

Supplementary material: [Project Report](https://docs.google.com/document/d/1Sigr9HhmPymHzbJX-EF2Tea8mxtSUPC1gKSpOc9DVfs/edit?usp=sharing) · [Presentation Slides](https://docs.google.com/presentation/d/1woHDbPli0bdPq_1W8SFMBsGtnQiZ-gA8k1agyP44Wos/edit?usp=sharing)

## References

1. A. Kumar and P. Shanmugavadivu, *"Partially Occluded Face Recognition using Dynamic Time Warping,"* International Journal of Engineering & Technology, 7(2.22), 31, 2018.
2. Z. Liu, P. Luo, X. Wang, and X. Tang, *"Deep Learning Face Attributes in the Wild,"* ICCV, 2015.
