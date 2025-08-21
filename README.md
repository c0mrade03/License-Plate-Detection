# License Plate Detection using YOLOv8 and Faster R-CNN

This project provides a comparative analysis of two popular deep learning models, YOLOv8 and Faster R-CNN, for the task of object detection, specifically targeting vehicle license plates. The goal is to implement, train, and evaluate both architectures on a custom dataset to compare their performance.

## Project Overview

This repository contains two Jupyter notebooks, each dedicated to one of the models:

1.  **`usecase-part2-yolo.ipynb`**: Implements the state-of-the-art YOLOv8 model for license plate detection.
2.  **`Usecase2_Part2_FasterRCNN(1).ipynb`**: Implements the classic Faster R-CNN model with a ResNet-50 backbone using PyTorch.

Both notebooks cover the end-to-end process of loading a custom dataset, preprocessing images and annotations, training the model, and evaluating its performance.

## Performance & Results

The models were trained and validated on the same custom dataset, yielding the following results:

| Model          | mAP@.5 (IoU=0.5) | Precision | Recall |
| :------------- | :--------------: | :-------: | :----: |
| **YOLOv8** |     **0.94** |  **0.88** | **0.93** |
| **Faster R-CNN** |       0.84       |     -     |   -    |

The YOLOv8 model demonstrated superior performance in this specific task, achieving a higher mAP score. The Faster R-CNN model also trained successfully, showing its capability in localizing the license plates.

## Key Features

* **Custom Data Handling**: Includes scripts for parsing XML (Pascal VOC) and YOLO format annotations.
* **Model Training**: Complete training pipelines for both YOLOv8 and Faster R-CNN.
* **Performance Evaluation**: Quantitative analysis using standard object detection metrics like mean Average Precision (mAP).
* **Visualization**: Code to draw bounding boxes on images to visualize model predictions.

## Technologies Used

* Python 3
* PyTorch
* Ultralytics YOLOv8
* Torchvision
* OpenCV
* NumPy
* Matplotlib

## How to Use

1.  Clone the repository.
2.  Ensure you have the required libraries installed. You can typically install them using pip:
    ```bash
    pip install torch torchvision ultralytics opencv-python numpy matplotlib
    ```
3.  Open and run the Jupyter notebooks (`.ipynb` files) in an environment like Jupyter Lab or Google Colab.
4.  Make sure to adjust the dataset paths within the notebooks to point to your local data directories.
