# ForenSight-AI-Manipulated-Image-Detection-and-Localization
Detecting and localizing  AI image edits with PyTorch, using the AutoSplice dataset.
# ForenSight: AI-Manipulated Image Detection and Localization

ForenSight is a deep learning project that aims to detect whether an image has been manipulated using text-prompt AI editing, and to highlight the edited region.

> **Status: work in progress.** The data manifest is being corrected before the model is retrained. No evaluation results are reported yet.

## Features

- Image-level classification: authentic or manipulated
- Pixel-level localization of manipulated regions
- Optional caption input for image and text comparison using CLIP
- Training and evaluation workflow in Google Colab

## Model

- **RGB backbone:** EfficientNet-B0 (pretrained)
- **Forensic branch:** extracts manipulation-related features
- **Text and image encoder:** CLIP ViT-B/32 (frozen)
- **Outputs:** classification score and segmentation mask
- **Loss:** classification loss, binary cross-entropy and Dice loss

## Dataset

This project uses the [AutoSplice dataset](https://github.com/shanface33/AutoSplice_Dataset), which contains 2,273 authentic and 3,621 manipulated images created with DALL-E 2. Manipulated images come in JPEG quality 100, 90 and 75, with masks and captions.

The dataset is not included in this repository. It is for non-commercial academic research only, and access must be requested from its authors.

## Workflow

1. Extract AutoSplice and prepare the caption metadata.
2. Build a manifest with a 70/15/15 train, validation and test split, grouped by source image.
3. Validate the manifest.
4. Train the model.
5. Evaluate on the test split.
6. Export the trained model for inference.

## How to Run

1. Open `ForenSight_AutoSplice_Colab.ipynb` in Google Colab and select a GPU runtime.
2. Place the project code and the AutoSplice archive in Google Drive.
3. Update the paths in the notebook.
4. Run the cells in order.

## Tech Stack

Python, PyTorch, timm, Hugging Face Transformers, OpenCV, pandas, scikit-learn

## Citation

```bibtex
@inproceedings{jia2023autosplice,
  title     = {AutoSplice: A Text-prompt Manipulated Image Dataset for Media Forensics},
  author    = {Jia, Shan and Huang, Mingzhen and Zhou, Zhou and Ju, Yan and Cai, Jialing and Lyu, Siwei},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  pages     = {893--903},
  year      = {2023}
}
```
