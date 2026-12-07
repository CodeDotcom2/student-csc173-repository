# CSC173 Deep Computer Vision Project Progress Report
**Student:** Sheldon Ed T. Enario, 2023-1838  
**Date:**   
**Repository:** [https://github.com/CodeDotcom2/student-csc173-repository](https://github.com/CodeDotcom2/student-csc173-repository)  


## 📊 Current Status
| Milestone | Status | Notes |
|-----------|--------|-------|
| Dataset Preparation | ✅ Completed | 120,000 images downloaded/preprocessed |
| Initial Training | ⏳ Not Started | CNN architecture currently being developed |
| Baseline Evaluation | ⏳ Pending | Awaiting initial model training |
| Model Fine-tuning | ⏳ Not Started | Planned for tomorrow |

## 1. Dataset Progress
- **Total images:** 120,000
- **Train/Val/Test split:** 66.67%/16.67%/16.67% (80,000/20,000/20,000)
- **Classes implemented:** 2 classes: FAKE (AI-generated), REAL (real images)
- **Preprocessing applied:** RGB conversion, ToTensor(), normalization (mean = 0.5, standard deviation = 0.5), DataLoader preparation (batch size = 64)

**Sample data preview:**


## 2. Training Progress

**Training Curves (so far)**
![Loss Curve](images/loss_curve.png)
![mAP Curve](images/map_curve.png)

**Current Metrics:**
| Metric | Train | Val |
|--------|-------|-----|
| Loss | Not yet available | Not yet available |
| mAP@0.5 | Not yet available | Not yet available |
| Precision | Not yet available | Not yet available |
| Recall | Not yet available | Not yet available |

## 3. Challenges Encountered & Solutions
| Issue | Status | Resolution |
|-------|--------|------------|
| GPU connection taking too long | ✅ Addressed | Continued development using CPU instead of waiting for GPU access |
| Hugging Face authentication warning | ✅ Resolved | Dataset downloaded successfully without authentication |
| Low-resolution images | ✅ Understood | Confirmed CIFAKE images are 32×32 pixels; nearest-neighbor interpolation used for clearer visualization |

## 4. Next Steps (Before Final Submission)
- [ ] Complete training (50 more epochs)
- [ ] Hyperparameter tuning (learning rate, augmentations)
- [ ] Baseline comparison (vs. original pre-trained model)
- [ ] Record 5-min demo video
- [ ] Write complete README.md with results
