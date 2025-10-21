# Object Detection on the KITTI Dataset

## Overview
This repository contains multiple **object detection models** trained and evaluated on the **KITTI dataset**.  
Each model was **fine-tuned for 10 epochs** and evaluated using metrics such as **mAP@IoU** and **oLRP**.

The attached `.ipynb` notebooks include implementations for all models used, except for `visualizations.ipynb`, which is dedicated to result visualization.

---

## Models Implemented
The following pretrained models from [TorchVision Model Zoo](https://pytorch.org/vision/stable/models.html#object-detection-instance-segmentation-and-person-keypoint-detection) were used:

- `fasterrcnn_resnet50_fpn`  
- `fasterrcnn_resnet50_fpn_v2`  
- `fasterrcnn_mobilenet_v3_large_fpn`  
- `fasterrcnn_mobilenet_v3_large_320_fpn`  
- `fcos_resnet50_fpn`  
- `retinanet_resnet50_fpn`  
- `retinanet_resnet50_fpn_v2`  
- `ssd300_vgg16`  
- `ssdlite320_mobilenet_v3_large`

Each notebook is intuitively named according to the model used.

---

## Dataset
The project uses the **KITTI dataset** for object detection tasks.

### Running on Google Colab
1. The dataset is automatically downloaded to **Google Drive** during the first run.  
   - Set `download=True` initially to download the dataset.
   - For subsequent runs, set `download=False` to use the existing dataset directly.
2. Mount your Drive in Colab to access the dataset.
3. All necessary libraries are preinstalled in Colab except `pycocotools`, which can be installed using the provided command in the notebook.

### Running Locally
If running locally:
- Remove the Google Drive mounting code.
- Download the KITTI dataset locally.
- Install all required dependencies as referenced in the project report.

---

## Visualization
- The `visualizations.ipynb` notebook demonstrates **bounding box visualizations** on KITTI dataset images.
- These visualizations compare outputs from different trained models.

---

## Report
The complete project report can be found in:  
📄 **Group_14_Report.pdf**

---

## Model Weights
All trained model weights are available at:  
🔗 [Google Drive Folder](https://drive.google.com/drive/folders/1UXLZJvbbIwIIAAC5vSL2JY6NSA1fzEvc?usp=sharing)

---

## Notes
- Model file names are **self-explanatory** and correspond to the specific architectures used.  
- The repository is best executed using **Google Colab** for a hassle-free setup.

---
