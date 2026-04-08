# PPE Detector

A Jupyter notebook for detecting Personal Protective Equipment (PPE) using YOLOv8.

## Description

This project implements a PPE detection system using the YOLOv8 object detection model. It can detect various PPE items such as helmets, safety vests, gloves, etc., in images.

The notebook includes:
- Dataset download and setup
- Data visualization with bounding boxes
- Model training
- Inference on test images

## Requirements

- Python 3.8+
- Jupyter Notebook
- ultralytics (YOLOv8)
- kagglehub
- OpenCV
- Matplotlib
- PyYAML

## Installation

1. Clone or download this repository.

2. Install the required packages:
   ```bash
   pip install ultralytics kagglehub opencv-python matplotlib pyyaml
   ```

3. Ensure you have access to the Kaggle dataset. You may need to set up Kaggle API credentials if not already done.

## Usage

1. Open the `PPE_detector.ipynb` notebook in Jupyter.

2. Run the cells in order:
   - Change directory to the project folder
   - Install ultralytics
   - Import necessary libraries
   - Download the dataset from Kaggle
   - Set up the dataset folders
   - Visualize training images with bounding boxes
   - Train the YOLO model
   - Run inference on test images
   - Display prediction results

## Dataset

The dataset is downloaded from Kaggle: [PPE Dataset for YOLOv8](https://www.kaggle.com/shlokraval/ppe-dataset-yolov8)

It contains images of various PPE items with corresponding YOLO format labels.

## Training

The model is trained using YOLOv8 small model (yolov8s.pt) with:
- 50 epochs
- Image size: 640x640
- Batch size: 8
- Early stopping patience: 15

## Inference

After training, the notebook runs inference on test images and saves the results with bounding boxes drawn on the images.

## Notes

- The notebook was originally designed for Google Colab. Some paths may need adjustment if you run it locally.
- Training may take several hours depending on your hardware.
- Adjust hyperparameters in the training cell as needed for your use case.

## License

Please check the license of the dataset used.</content>
<parameter name="filePath">README.md
