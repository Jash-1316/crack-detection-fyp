# Week 1: Canny Edge Detection Baseline

## Strong result
On dark, sharp cracks (00003, 00004), Canny traced the crack well at (100, 200) and (150, 250).

## False alarm (crack-free surface)
On a crack-free concrete image (sample_neg/00007), Canny detected edges from pits, specks and a dark stain. Lower thresholds added widespread noise; higher thresholds reduced it, but the largest stain was still outlined.

## Missed sections
On cracks with lighter sections (00005, 00010), higher thresholds fragmented the crack or lost sections. Lower thresholds restored them but added noise.

## Conclusion
No single threshold pair worked for all images. Canny cannot tell cracks from other surface features, which motivates a trained CNN.

## Week 2: Baseline CNN

Baseline CNN (3 conv layers, 128x128 input, 5 epochs) reached 99.39% validation accuracy on the METU dataset, compared with Canny, which could not distinguish cracks from surface features.

- Train/validation split: 80/20
- Optimizer: Adam, loss: binary cross-entropy
- Training time: about 20 to 35 seconds per epoch on a T4 GPU
- Note: this dataset is clean and uniform, so real-world photos will be a harder test.
