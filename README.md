
# Pedestrian Emotion Detection Using Classical Machine Learning

## Overview

This project explores facial expression recognition
using classical machine learning and computer vision
techniques.

Developed at the German International University (GIU),
the project investigates how facial expressions can
be classified from images and video footage using
handcrafted feature extraction techniques and
supervised machine learning algorithms.

The project is motivated by potential applications
in autonomous vehicles and intelligent transportation
systems, particularly pedestrian behavior understanding.

## Project Objectives

- Develop a facial expression classification system.
- Perform image preprocessing and enhancement.
- Extract meaningful visual features from facial images.
- Implement HOG and SIFT feature extraction.
- Apply the Bag of Visual Words representation.
- Train and compare classical machine learning models.
- Evaluate classification accuracy and F1-score.
- Implement a real-time video classification demo.
- Explore potential applications in pedestrian
  behavior analysis.

## Dataset

The project uses the Extended Cohn-Kanade (CK+)
facial expression dataset for model development
and evaluation.

The classification task focuses on facial expressions
associated with categories including:

- Anger
- Happiness
- Sadness
- Fear
- Surprise

## Project Methodology

### Phase 1: Image Preprocessing

Prepared facial images for feature extraction
and machine learning through:

- Grayscale conversion
- Image resizing
- Histogram equalization

These preprocessing techniques were applied to
standardize image inputs and improve visual
feature representation.

### Phase 2: Feature Extraction

Two classical computer vision feature extraction
techniques were explored.

#### Histogram of Oriented Gradients (HOG)

Extracts features based on the distribution of
local gradient orientations within an image.

HOG captures structural information, edges,
and visual patterns associated with facial
expressions.

#### Scale-Invariant Feature Transform (SIFT)

Extracts local image keypoints and descriptors
to represent distinctive visual features.

SIFT was combined with the Bag of Visual Words
approach to create feature representations
suitable for machine learning classification.

#### Bag of Visual Words (BoVW)

Transforms local image descriptors into
fixed-length feature representations based
on a visual vocabulary.

This enables the use of SIFT-based features
with classical machine learning classifiers.

### Phase 3: Machine Learning Model Training

Trained and compared multiple supervised
machine learning classification algorithms.

#### Support Vector Machine (SVM)

A classification algorithm that learns decision
boundaries between different expression classes.

#### Random Forest

An ensemble learning algorithm that combines
multiple decision trees for classification.

#### Logistic Regression

A statistical classification algorithm used
to predict facial expression categories.

### Phase 4: Model Evaluation

Evaluated and compared the trained machine
learning models using:

- Accuracy
- F1-score

The evaluation focused on comparing classification
performance across different machine learning
algorithms and feature representations.

### Phase 5: Real-Time Video Classification

Implemented a real-time facial expression
classification demonstration using OpenCV.

The trained machine learning model was applied
to pedestrian video footage to generate facial
expression predictions.

## Machine Learning Pipeline

1. Load facial expression images from the CK+ dataset.
2. Apply grayscale conversion.
3. Resize images.
4. Perform histogram equalization.
5. Extract HOG or SIFT features.
6. Apply Bag of Visual Words for SIFT descriptors.
7. Train classical machine learning classifiers.
8. Evaluate model performance.
9. Apply the trained model to video footage.
10. Generate facial expression predictions.

## Technologies and Techniques

| Technology / Technique | Purpose |
|---|---|
| Python | Machine learning and computer vision implementation |
| OpenCV | Image processing and video classification |
| HOG | Gradient-based feature extraction |
| SIFT | Local image feature extraction |
| Bag of Visual Words | Fixed-length feature representation |
| SVM | Supervised classification |
| Random Forest | Ensemble classification |
| Logistic Regression | Statistical classification |
| CK+ Dataset | Facial expression data for model development |

## Model Evaluation

The following classification models were compared:

| Model | Evaluation Metrics |
|---|---|
| Support Vector Machine | Accuracy and F1-score |
| Random Forest | Accuracy and F1-score |
| Logistic Regression | Accuracy and F1-score |

The evaluation compares the effectiveness of
classical machine learning algorithms for
facial expression recognition.

## Key Features

- Facial expression classification
- Image preprocessing and enhancement
- Grayscale conversion
- Histogram equalization
- HOG feature extraction
- SIFT feature extraction
- Bag of Visual Words representation
- Classical machine learning classification
- Multiple model comparison
- Accuracy and F1-score evaluation
- Real-time video classification using OpenCV

## Potential Applications

- Intelligent transportation systems
- Autonomous vehicle research
- Pedestrian behavior analysis research
- Human-computer interaction
- Facial expression recognition
- Computer vision research

## Limitations and Responsible AI Considerations

Facial expressions do not necessarily reveal a
person's actual emotional state or intentions.

The CK+ dataset contains facial expressions
captured under controlled conditions, which may
differ from real-world pedestrian environments.

Factors such as lighting, camera angles, facial
occlusion, and individual differences may affect
classification performance.

This project is an academic prototype and is
not intended for safety-critical autonomous
vehicle decision-making.

## Project Outcomes

The project demonstrates the application of
classical machine learning and computer vision
techniques to facial expression recognition.

Multiple feature extraction techniques and
classification algorithms were explored and
evaluated using accuracy and F1-score.

A real-time video demonstration was developed
using OpenCV to illustrate the application
of the trained classification model.

## Skills Developed

- Machine Learning
- Computer Vision
- Python Programming
- Image Processing
- Feature Extraction
- Supervised Learning
- Classification Algorithms
- Model Training
- Model Evaluation
- OpenCV
- Video Processing
- Analytical Thinking

## Project Information

- University: German International University (GIU)
- Duration: April 2025
- Project Type: Academic Machine Learning Project
- Domain: Computer Vision and Artificial Intelligence
- Dataset: Extended Cohn-Kanade (CK+)
- Approach: Classical Machine Learning

## References

- OpenCV Documentation
- https://docs.opencv.org/

- Scikit-learn Documentation
- https://scikit-learn.org/stable/

- Extended Cohn-Kanade Dataset (CK+)
- https://doi.org/10.1109/CVPRW.2010.5543262

