Welcome to the AFODS-Sensor-Fusion-Code wiki!

# GRU Model Architecture for Proactive Assessment

This page details the implementation specifics of the Gated Recurrent Unit (GRU) model used in the AFODS pipeline for predicting human falls (Section 2.2, Predictive Threat Assessment).

## Input Data Specification
[cite_start]The model processes a time-series input sequence of[cite: 438]:
* **Normalized 2D Human Pose Keypoints:** Derived from the lightweight pose estimation model.
* **Bounding Box Center Coordinates:** Normalized to the camera frame.
* **Sequence Length:** 1-2 seconds of temporal data.

## Network Parameters
* **Model Type:** Gated Recurrent Unit (GRU)
* **Hidden Layers:** [Specify Number, e.g., 2 or 3]
* **Units per Layer:** [Specify Number, e.g., 128 or 256]
* **Output Layer:** Softmax layer for classifying motion into categories (e.g., 'Stable,' 'Staggering,' 'Falling').

[Link to the relevant Python file in your repository, e.g., `src/gru_model/gru_model.py`]