The attached ipynb notebooks are for the models which were executed for performing object detection in for the KITTI dataset ( apart from the visualizations.ipynb )
These models include :
fasterrcnn_resnet50_fpn
fasterrcnn_resnet50_fpn_v2
fasterrcnn_mobilenet_v3_large_fpn
fasterrcnn_mobilenet_v3_large_320_fpn
fcos_resnet50_fpn
retinanet_resnet50_fpn
retinanet_resnet50_fpn_v2
ssd300_vgg16
ssdlite320_mobilenet_v3_large

These were taken from : https://pytorch.org/vision/stable/models.html#object-detection-instance-segmentation-and-person-keypoint-detection

These models were finetuned for 10 epochs on the KITTI dataset and evaluated using metrics like MAP@IoU and oLRP

To run this on your device, we suggest using colab as we download the dataset on drive and mount it in the colab notebook

Initially in the KITTI dataset , it needs to be set as download = True so that the dataset is downloaded to the Drive, then later set it to False and directly access it
No need to worry about libraries in colab as only pycocotools needs to installed which is already given in the notebook , user just needs to run it
If required to run locally then remove the drive mounting code and download the dataset locally, and libraies need to installed accordingly, these are referenced in the report

The model file names are intuitive , can be understood by looking at the notebook names

The visualizations.ipynb notebook consists of visualizaing of bounding boxes in the images of KITTI dataset obtained by different models

Group_14_Report.pdf is the report of the project 

The wieghts for all the models are available at : https://drive.google.com/drive/folders/1UXLZJvbbIwIIAAC5vSL2JY6NSA1fzEvc?usp=sharing