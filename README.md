# Real-time Face Identification using CNN
This project is a real-time face Identification system built using Python, OpenCV, and TensorFlow/Keras. It detects faces from a webcam feed, recognizes individuals using a trained deep learning model, and in future can be extended for automatic attendance tracking.

## Features
-  Real-time face detection using OpenCV Haar Cascade
-  Custom CNN model for face recognition
-  Multi-class student identification
-  Live webcam-based prediction
-  Confidence-based classification with unknown filtering
-  Label mapping system for student identity
-  Automated dataset preprocessing (face extraction + cleaning)
-  Offline data augmentation for class balancing


## How It Works
### Dataset Preparation
   - Images are collected per student folder
   - Faces are extracted using Haar Cascade
### Preprocessing
   - Faces are resized to 224×224
   - Normalized to [0, 1]
   - Dataset is split into train/test sets
### Data Augmentation
   - Rotation, flipping, and brightness adjustment
   - Used to balance dataset size per class
### Model Training
   - Custom CNN with multiple convolution layers
   - Softmax output for multi-class classification
   - Trained using categorical cross-entropy loss
### Real-Time Prediction
   - Webcam captures frames
   - Faces are detected and cropped
   - Model predicts identity with confidence score
   - Results displayed live on screen


## Tech Stack
- Python 
- TensorFlow / Keras 
- OpenCV 
- NumPy 
- JSON (Label Mapping) 


## Output Example
- Green box → Recognized student (high confidence)
- Red box → Unknown / low confidence face