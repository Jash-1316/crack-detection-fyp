# Week 1: Canny Edge Detection Baseline

## Strong result
On dark, sharp cracks (00003, 00004), Canny traced the crack well at (100, 200) and (150, 250).

## False alarm (crack-free surface)
On a crack-free concrete image (sample_neg/00007), Canny detected edges from pits, specks and a dark stain. Lower thresholds added widespread noise; higher thresholds reduced it, but the largest stain was still outlined.

## Missed sections
On cracks with lighter sections (00005, 00010), higher thresholds fragmented the crack or lost sections. Lower thresholds restored them but added noise.

## Conclusion
No single threshold pair worked for all images. Canny cannot tell cracks from other surface features, which motivates a trained CNN.