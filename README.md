# Few-shot solar-cell defect detection: interactive demo

Live page: https://bipuladk60.github.io/pv-fewshot-demo/

This repository holds only the built demo page (`index.html`, one self-contained file). It runs a few-shot experiment in the browser: a defect detector trained on one solar-cell type (monocrystalline or polycrystalline) is moved to the other type using K labelled examples. You pick the test fold, the direction and K, draw a random support set, and see the ROC AUC of three methods and the test cells ranked by how likely they are to be defective.

Features are frozen DINOv2 ViT-B/14 embeddings stored at 8-bit precision. The red ticks on the AUC bars are averages over 100 random draws, so a lucky single draw is not mistaken for the typical result.

## Licence

The page embeds thumbnails from the ELPV dataset (Buerhop-Lutz et al., 2018; Deitsch et al., 2019, 2021), licensed CC BY-NC-SA 4.0. The page is non-commercial and shared under the same licence: https://creativecommons.org/licenses/by-nc-sa/4.0/

Bipul Adhikari, University of Southern Mississippi, December 2026.
