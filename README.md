# Syntecxhub_Hand_Gesture_Recognition

A computer vision project that recognizes **hand gestures in real time** using a webcam. The system detects the user's hand, extracts important hand landmarks, and identifies predefined gestures using image processing and machine learning techniques.

## 📌 Project Overview

**Hand Gesture Recognition** is a computer vision application designed to understand human hand movements and convert them into meaningful gesture labels.

The project can be used for:

* Human-computer interaction
* Touchless control systems
* Accessibility applications
* Smart interfaces
* Gesture-based navigation
* Computer vision learning

## 🎯 Objectives

The main objectives of this project are:

* Detect hands from a live webcam feed.
* Identify important hand landmarks.
* Extract useful features from detected hands.
* Recognize predefined hand gestures.
* Display the recognized gesture in real time.

## 🛠️ Technologies Used

* **Python**
* **OpenCV**
* **MediaPipe**
* **NumPy**
* **Machine Learning**
* **Webcam / Computer Vision**

## 📂 Project Structure

```text
Syntecxhub_Hand_Gesture_Recognition/
│
├── dataset/
│   └── gesture_data.csv
│
├── models/
│   └── gesture_model.pkl
│
├── src/
│   ├── data_collection.py
│   ├── preprocessing.py
│   ├── train_model.py
│   └── gesture_recognition.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

> The exact file structure can be modified according to your implementation.

## ⚙️ How It Works

The system follows these major steps:

```text
Webcam
   ↓
Capture Video Frame
   ↓
Hand Detection
   ↓
Hand Landmark Extraction
   ↓
Feature Processing
   ↓
Machine Learning Model
   ↓
Gesture Prediction
   ↓
Display Gesture
```

### 1. Video Capture

OpenCV captures frames from the computer's webcam.

### 2. Hand Detection

MediaPipe is used to detect the hand and identify its landmarks.

A hand can be represented using multiple landmark points corresponding to:

* Wrist
* Thumb
* Index finger
* Middle finger
* Ring finger
* Little finger

### 3. Feature Extraction

The detected landmark coordinates are converted into numerical features that can be provided to the machine learning model.

### 4. Gesture Classification

The extracted features are passed to the trained model, which predicts the corresponding gesture.

### 5. Real-Time Prediction

The predicted gesture is displayed on the webcam screen.

## ✋ Example Gestures

Depending on the trained dataset, the system can recognize gestures such as:

| Gesture   | Example |
| --------- | ------- |
| Fist      | ✊       |
| Open Palm | ✋       |
| Thumbs Up | 👍      |
| Peace     | ✌️      |
| Pointing  | ☝️      |

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Syntecxhub_Hand_Gesture_Recognition.git
```

### 2. Navigate to the project

```bash
cd Syntecxhub_Hand_Gesture_Recognition
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

## ▶️ Running the Project

Run the main recognition script:

```bash
python src/gesture_recognition.py
```

Allow the application to access your webcam.

The system will detect your hand and display the predicted gesture.

## 📊 Dataset

The dataset consists of hand landmark/features collected from different gesture classes.

Each sample contains numerical features extracted from the detected hand landmarks along with its corresponding gesture label.

Example:

```text
Feature 1 | Feature 2 | Feature 3 | ... | Gesture
---------------------------------------------------
0.12      | 0.34      | 0.56      | ... | Palm
0.21      | 0.45      | 0.61      | ... | Fist
```

## 🤖 Machine Learning

The project can use a classification algorithm to recognize gestures.

Possible models include:

* Random Forest
* Logistic Regression
* Support Vector Machine
* K-Nearest Neighbors
* Decision Tree

The trained model receives the extracted hand features and predicts the gesture class.

## 📈 Evaluation

The model can be evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

Example:

```text
Accuracy: XX%
Precision: XX%
Recall: XX%
F1 Score: XX%
```

Replace these values with the actual results obtained from your model.

## 💡 Applications

Hand gesture recognition can be used in:

* Touchless user interfaces
* Smart home control
* Gaming
* Virtual reality
* Accessibility tools
* Presentation control
* Robotics
* Human-computer interaction

## 🔮 Future Improvements

Possible future improvements include:

* Add more gesture classes.
* Improve recognition accuracy.
* Support both hands simultaneously.
* Recognize dynamic gestures.
* Add voice feedback.
* Integrate gesture commands with applications.
* Build a web-based interface.
* Deploy the model as an API.
* Improve performance under different lighting conditions.

## 🐛 Troubleshooting

### Webcam is not detected

Check that your webcam is available and try changing the camera index in the OpenCV code:

```python
cap = cv2.VideoCapture(0)
```

You can try:

```python
cap = cv2.VideoCapture(1)
```

### MediaPipe installation issue

Try upgrading pip:

```bash
python -m pip install --upgrade pip
```

Then reinstall the required dependencies:

```bash
pip install -r requirements.txt
```

## 📦 Requirements

Example `requirements.txt`:

```text
opencv-python
mediapipe
numpy
pandas
scikit-learn
joblib
```

Use the versions that match your actual project environment.

## 👩‍💻 Author

**Amruta More**

Information Technology Student

### Project

**Syntecxhub Hand Gesture Recognition**

---

## ⭐ Acknowledgement

This project was developed as part of a **Syntecxhub internship/project task** to gain practical experience in Python, computer vision, machine learning, and real-time hand gesture recognition.

## 📄 License

This project is intended for educational and learning purposes.
