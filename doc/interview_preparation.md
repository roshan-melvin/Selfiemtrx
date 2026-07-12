# Selfiemtrx Interview Preparation Notes

Use this as a quick revision sheet before the interview. Keep the answers short, confident, and tied to the actual project flow.

## 1. One-Line Project Summary

Selfiemtrx is a cross-platform biometric analysis system built with Flutter and a Flask ML backend that analyzes selfies or images to estimate attributes such as age, gender, emotion, race, height, weight range, and object dimensions.

## 2. What Problem It Solves

- It turns a simple selfie into useful biometric and visual-analysis insights.
- It combines multiple vision models into one workflow instead of using separate tools.
- It supports mobile, web, and backend processing in one product.
- It emphasizes privacy by processing images temporarily and deleting them after analysis.

## 3. Target Issue

- People need a fast way to extract useful biometric insights from a selfie or image.
- Single-model approaches are limited when the task needs face analysis, depth estimation, and object detection together.
- Manual measurement or estimation from images is slow and inconsistent.
- Users need a cross-platform solution that works on mobile and web.

## 4. Solution

- Build a Flutter-based app that captures or uploads an image.
- Send the image to a Flask backend for analysis.
- Combine DeepFace, YOLO, MiDaS, MTCNN, and Detectron2 in one pipeline.
- Estimate age, gender, emotion, race, height, weight range, and object dimensions from the same image.
- Process images temporarily and delete them after analysis to reduce privacy risk.

## 5. High-Level Project Flow

The simplest way to explain the workflow is:

1. User logs in or opens the app.
2. User captures a selfie or uploads an image.
3. The Flutter app converts the image to base64 and sends it to the Flask API.
4. The backend runs face analysis, height estimation, and object detection.
5. The backend fuses the outputs and returns structured JSON results.
6. The app displays the results and lets the user share or download them.

Short interview version:

"The app captures an image, sends it to the backend, the backend runs multiple ML models, and the app displays the final biometric results."

## 6. Architecture

### Frontend

- Built in Flutter/Dart.
- Handles login, navigation, image capture/upload, loading states, and result display.
- Uses Firebase initialization and subscription logic in the app startup.

### Backend

- Built in Flask/Python.
- Exposes an `/analyze` endpoint.
- Accepts base64 images and country data.
- Coordinates face, height, and object analysis.

### ML Components

- DeepFace for age, gender, emotion, and race.
- YOLO and MTCNN for person/head detection and height estimation.
- MiDaS for depth estimation.
- Detectron2 for object detection.

## 7. Important Models and What They Do

### DeepFace

Used for face-based analysis:

- Age
- Gender
- Emotion
- Race

### YOLO

Used to detect the person and other relevant objects in the image.

### MTCNN

Used for face landmark detection, which helps estimate head position and head height.

### MiDaS

Used for depth estimation, which improves height estimation accuracy.

### Detectron2

Used for object detection and object bounding boxes, which support scaling and object-based measurements.

## 8. Core Formulas To Remember

These are the main formulas from the project documentation.

### Head-to-Body Ratio Correction

Used to estimate total height:

$$
\text{Corrected Estimated Height} = \frac{\text{Estimated Head Height}}{\text{Head-to-Body Ratio}}
$$

### Depth and Focal-Length Based Height Estimation

Converts pixel head height into real-world height:

$$
\text{Head Height (cm)} = \frac{\text{Pixel Head Height} \times \text{Depth}}{\text{Focal Length (pixels)}} \times 100
$$

### Reference Object-Based Height Estimation

Uses a known object in the image for scaling:

$$
\text{Head Height (cm)} = \text{Pixel Head Height} \times \left(\frac{\text{Reference Object Real Height}}{\text{Reference Object Height (pixels)}}\right) \times \left(\frac{\text{Depth Head}}{\text{Depth Reference}}\right) \times 100
$$

### Object Height In Pixels

$$
\text{Object Height (pixels)} = y_2 - y_1
$$

Where:

- $y_2$ is the bottom y-coordinate of the bounding box.
- $y_1$ is the top y-coordinate of the bounding box.

## 9. How The Height Estimation Works

You can explain it like this:

- The system first detects the person in the image.
- It then detects facial landmarks to estimate head height.
- MiDaS provides depth information for the person region.
- The estimated head height is converted into real-world height using focal length and depth.
- If a reference object is available, the estimate is refined using object scaling.
- A dataset-based correction step is also used to improve the final height estimate.

One-line version:

"Height is estimated using a combination of head landmarks, depth cues, focal length, and reference object scaling."

## 10. Data Flow In The Backend

The backend in [ML/main.py](/workspaces/Selfiemtrx/ML/main.py) does the following:

- Receives the base64 image from the app.
- Saves it temporarily.
- Runs DeepFace analysis for age, gender, emotion, and race.
- Runs height estimation with depth and reference-based logic.
- Runs object detection to identify objects and person bounding boxes.
- Scales object dimensions when person height is available.
- Deletes the temporary image after processing.
- Returns a JSON response with all results.

## 11. What The App Does

The Flutter app in [App/lib/main.dart](/workspaces/Selfiemtrx/App/lib/main.dart) and [App/lib/screens/home_screen.dart](/workspaces/Selfiemtrx/App/lib/screens/home_screen.dart) handles:

- App initialization.
- Firebase setup.
- Authentication state routing.
- Camera or gallery input.
- Sending the image to the backend.
- Loading/progress screens.
- Showing analysis results.
- Sharing and downloading result images.

## 12. Privacy And Security Talking Points

- Images are processed temporarily.
- Temporary files are deleted after analysis.
- The app sends only what is needed for analysis.
- The flow is designed to minimize stored personal image data.

## 13. User-Facing Features

- Capture selfie from camera or upload from gallery.
- Get age, gender, emotion, and race predictions.
- Get height estimates from multiple methods.
- See detected objects in the image.
- Share or download the final result image.
- Use the app across Android, iOS, and web.

## 14. Tech Stack

- Flutter / Dart for the frontend.
- Flask / Python for the backend.
- DeepFace, YOLO, Detectron2, MTCNN, and MiDaS for ML.
- Firebase for app services and authentication.
- OpenCV, NumPy, Pandas, PyTorch, and TensorFlow for image processing and model support.

## 15. Strong Interview Answers

### Tell me about this project.

"Selfiemtrx is a Flutter-based cross-platform biometric analysis app backed by Flask and multiple computer vision models. It analyzes selfies to estimate age, gender, emotion, race, height, weight range, and object dimensions, and it returns the results in a clean UI."

### What was technically challenging?

"The hardest part was combining different ML models into one pipeline and making the height estimation reliable using depth, landmarks, and reference objects."

### Why did you use multiple models?

"Because each model solves a different part of the problem. DeepFace handles facial attributes, YOLO and Detectron2 handle object detection, MiDaS handles depth, and MTCNN improves face landmark detection."

### How does the app send images to the backend?

"The Flutter app converts the image into base64 and sends it to the Flask `/analyze` endpoint as JSON."

### How is privacy handled?

"Images are only stored temporarily during processing and are deleted right after the analysis is complete."

## 16. Good Phrases To Use

- "multi-model vision pipeline"
- "cross-platform biometric analysis"
- "dataset-assisted refinement"
- "depth-aware height estimation"
- "privacy-conscious temporary processing"
- "real-time feedback to the app"

## 17. If They Ask For Improvements

You can say:

- Better calibration for camera focal length.
- More robust height estimation across different camera angles.
- Stronger result validation with larger datasets.
- Faster inference and lighter model deployment.
- More detailed analytics and trend history for users.

## 18. Short Final Pitch

"Selfiemtrx is a cross-platform AI biometric analysis system that combines Flutter and Flask with multiple computer vision models to analyze selfies and estimate personal and object-related metrics in a privacy-aware way."
