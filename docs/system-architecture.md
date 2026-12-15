# System Architecture

## 1. Purpose

This document describes the planned architecture of the Urban Traffic Intelligence System.

The system will process traffic-camera video, detect and classify vehicles, track their movement, calculate traffic statistics, and present the results in a dashboard.

**Project status:** This is a proposed design. The detection, tracking, analytics, and dashboard components have not been implemented yet.

## 2. High-Level Workflow

```mermaid
flowchart TD
    A[Traffic Video Input] --> B[Frame Extraction]
    B --> C[Preprocessing]
    C --> D[CNN Vehicle Detector]
    D --> E[Vehicle Tracking]
    E --> F[Traffic Analytics]
    F --> G[Dashboard]
```

## 3. Main Components

### 3.1 Video Input

- Input: recorded traffic-camera video.
- Later extension: live camera stream, if a suitable source is available.
- Videos will be selected and prepared according to their dataset licenses.

### 3.2 Frame Extraction and Preprocessing

OpenCV will be used to read video frames and prepare images for the detection model.

Planned tasks:
- Read video frames.
- Resize frames when needed.
- Convert image formats and normalize inputs as required by the model.
- Preserve frame order and timestamps for tracking and counting.

### 3.3 Vehicle Detection

A CNN-based object detection model will locate vehicles in each frame.

Initial target classes:
- Car
- Motorcycle
- Bus
- Truck
- Bicycle

A pretrained TorchVision detector, such as Faster R-CNN with a ResNet-50 FPN backbone, may be evaluated as a learning baseline. The final model will be selected after dataset and hardware testing.

Expected detection output:
- Bounding box coordinates
- Predicted vehicle class
- Confidence score
- Frame identifier

### 3.4 Vehicle Tracking

A tracking algorithm will associate detections across consecutive frames so that the same vehicle can keep a consistent track ID.

SORT or ByteTrack are candidates for the initial implementation.

Expected tracking output:
- Track ID
- Vehicle class
- Bounding-box position over time
- Track history

### 3.5 Traffic Analytics

The analytics component will use detection and tracking results to calculate:

- Vehicle counts by class
- Vehicles crossing a virtual counting line
- Traffic volume over time
- Approximate traffic density and congestion indicators

Counting rules and congestion thresholds will be defined and validated during implementation. They are not fixed yet.

### 3.6 Dashboard

A Streamlit dashboard is planned to display:

- Processed traffic video with detection and tracking overlays
- Vehicle counts by class
- Traffic volume charts
- Traffic-density or congestion indicators
- Basic processing performance, such as FPS

The dashboard will report measured results from the implemented system; example values will not be presented as real measurements.

## 4. Planned Technology Stack

| Component | Candidate technology |
|---|---|
| Programming language | Python |
| Deep learning | PyTorch, TorchVision |
| Video processing | OpenCV |
| Object detection | CNN-based detector |
| Object tracking | SORT or ByteTrack |
| Dashboard | Streamlit |
| Version control | Git and GitHub |

## 5. Evaluation Plan

The system will be evaluated at both the detection and traffic-analysis levels.

| Area | Planned metrics |
|---|---|
| Object detection | Precision, Recall, mAP@0.5, mAP@0.5:0.95 |
| Vehicle counting | Mean Absolute Error (MAE) |
| Runtime performance | FPS and processing latency |
| Reliability | Performance across different videos and traffic conditions |

Dataset splitting will be performed by video where possible, rather than randomly splitting individual frames from the same video across training and test sets. This helps reduce data leakage.

## 6. Development Stages

1. Study CNN and computer-vision fundamentals.
2. Prepare the Python and PyTorch environment.
3. Explore and select a suitable licensed dataset.
4. Build and evaluate a vehicle-detection baseline.
5. Add multi-object tracking.
6. Implement vehicle counting and traffic analytics.
7. Build the Streamlit dashboard.
8. Evaluate the complete pipeline and document limitations.

