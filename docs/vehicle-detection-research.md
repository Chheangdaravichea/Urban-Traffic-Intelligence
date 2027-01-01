# Vehicle Detection Research

## 1. Introduction

Vehicle detection is a computer vision task that identifies vehicles in images or video frames and determines their locations.

In the Urban Traffic Intelligence project, vehicle detection is the first major step toward understanding traffic conditions.

The system aims to detect and classify different types of road vehicles, including:

- Car
- Motorcycle
- Bus
- Truck
- Bicycle

The detection system will process traffic images or video frames and produce bounding boxes, predicted class labels, and confidence scores.

## 2. What Is Object Detection?

Object detection combines two tasks:

1. **Classification:** Determine what an object is.
2. **Localization:** Determine where the object is located.

For example, given a traffic image, the model might predict:

- Class: Car
- Bounding box: (x_min, y_min, x_max, y_max)
- Confidence score: 0.95

A bounding box is a rectangle around a detected object.

A confidence score represents how confident the model is in its prediction. It is not necessarily the probability that the prediction is correct.

## 3. How CNNs Help Detect Vehicles

A Convolutional Neural Network (CNN) learns visual features from images.

The general process is:

### 3.1 Input Image

The system receives an image or a frame extracted from a traffic video.

### 3.2 Convolution Layers

Convolution layers apply filters to extract visual patterns.

Early layers can learn simple features such as:

- Edges
- Lines
- Corners
- Basic textures

Deeper layers can learn more complex visual patterns, such as vehicle parts and object-level features.

### 3.3 Feature Maps

The CNN produces feature maps that represent useful information extracted from the input image.

These features help the detection model recognize objects at different locations and scales.

### 3.4 Detection Head

The detection components use extracted features to predict:

- Object locations
- Object classes
- Confidence scores

The result is a collection of detected vehicles with their corresponding bounding boxes.

## 4. General Object Detection Pipeline

Our planned detection pipeline is:

1. Read a traffic image or video frame.
2. Preprocess the input.
3. Extract visual features using a CNN backbone.
4. Predict object locations and classes.
5. Filter low-confidence predictions and overlapping detections.
6. Return bounding boxes, labels, and confidence scores.
7. Visualize the detected vehicles.

This pipeline describes the general concept. The exact implementation will depend on the selected detection architecture.

## 5. Candidate Detection Architectures

We will investigate several CNN-based object detection architectures.

### 5.1 Faster R-CNN

Faster R-CNN is a two-stage object detection architecture.

Its main components include:

- CNN backbone: Extracts visual features.
- Region Proposal Network (RPN): Suggests regions that may contain objects.
- RoI processing and detection head: Classifies proposed regions and refines their bounding boxes.

Advantages:
- Strong detection accuracy in many applications.
- Uses region proposals to focus on potential objects.
- Available in PyTorch TorchVision.

Considerations:
- Two-stage detection can require more computation.
- Inference speed must be evaluated for video processing.

### 5.2 YOLO

YOLO is a family of one-stage object detectors.

It predicts object locations and classes through a single detection pipeline.

Advantages:
- Designed for efficient object detection.
- A useful candidate for real-time video applications.

Considerations:
- Performance depends on the model version and configuration.
- We must evaluate its accuracy and computational requirements.

### 5.3 SSD

Single Shot MultiBox Detector (SSD) is another one-stage object detection architecture.

It predicts object classes and bounding boxes from feature maps at different scales.

Advantages:
- Single-stage detection architecture.
- Can provide a balance between detection speed and accuracy.

Considerations:
- Performance depends on the backbone and input resolution.
- Small and distant vehicles may be challenging to detect.

## 6. Planned Vehicle Classes

The initial project target classes are:

| Class | Description |
|---|---|
| Car | Passenger cars |
| Motorcycle | Motorcycles and motorbikes |
| Bus | Public and passenger buses |
| Truck | Commercial and heavy trucks |
| Bicycle | Non-motorized bicycles |

The final class mapping will depend on the dataset annotations we select.

## 7. Evaluation Metrics

We will evaluate the detection model using:

### Precision

Measures how many predicted detections are correct.

### Recall

Measures how many actual objects the model successfully detects.

### Intersection over Union (IoU)

Measures the overlap between a predicted bounding box and its ground-truth bounding box.

### Mean Average Precision (mAP)

Measures detection performance across classes and confidence thresholds.

We plan to report:

- mAP@0.5
- mAP@0.5:0.95
- Precision
- Recall
- Inference speed (FPS)

These metrics will help us evaluate both detection quality and practical video-processing performance.

## 8. Project Direction

For the initial research stage, Faster R-CNN with a ResNet-50-FPN backbone is one candidate architecture because it is available in PyTorch TorchVision.

However, we have not finalized the architecture.

The final choice will consider:

- Detection accuracy
- Inference speed
- GPU memory requirements
- Dataset compatibility
- Implementation complexity

We will compare candidate models through experiments before making a final decision.

## 9. References

1. Ren et al. (2015). [Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks](https://arxiv.org/abs/1506.01497).
2. [PyTorch TorchVision Object Detection Models](https://docs.pytorch.org/vision/stable/models.html).
3. [TorchVision Faster R-CNN Documentation](https://docs.pytorch.org/vision/master/models/faster_rcnn.html).
4. [PyTorch Object Detection Fine-Tuning Tutorial](https://docs.pytorch.org/tutorials/intermediate/torchvision_tutorial.html).
