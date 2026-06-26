# Face Emotion Recognition with Deep Learning

A real-time facial emotion recognition system built with Python, TensorFlow/Keras, and OpenCV. This project can detect and classify 7 different human emotions from webcam footage.

## 🎯 Features
- Real-time emotion detection using your computer's webcam
- Deep learning CNN model trained on the FER-2013 dataset
- Detects 7 emotions: 😠 Angry, 🤢 Disgust, 😱 Fear, 😀 Happy, 😐 Neutral, 😢 Sad, 😲 Surprise
- Includes complete training pipeline and real-time detection notebook

## 📋 Project Structure
```
├── trainmodel.ipynb          # Model training notebook
├── realtimedetection.ipynb   # Real-time webcam detection
├── fullcode.ipynb            # Combined full project code
├── emotiondetector.h5        # Trained model weights
├── facialemotionmodel.h5     # Alternative trained model
├── model_checkpoint.h5       # Training checkpoint
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- TensorFlow
- OpenCV
- Keras
- NumPy
- Pandas
- Matplotlib
- PIL (Pillow)

### Installation
1. Clone the repository:
```bash
git clone https://github.com/EZZQAID/face-emotion-recognition.git
cd face-emotion-recognition
```

2. Install dependencies:
```bash
pip install tensorflow opencv-python keras numpy pandas matplotlib pillow
```

### Dataset Setup
This project uses the FER-2013 dataset. Download and organize your data as follows:
```
images/
├── train/
│   ├── angry/
│   ├── disgust/
│   ├── fear/
│   ├── happy/
│   ├── neutral/
│   ├── sad/
│   └── surprise/
└── validation/
    ├── angry/
    ├── disgust/
    ├── fear/
    ├── happy/
    ├── neutral/
    ├── sad/
    └── surprise/
```

### Usage
1. **Train the model** (optional, pre-trained models included):
   - Open `trainmodel.ipynb`
   - Run all cells to train your own emotion detection model

2. **Run real-time detection**:
   - Open `realtimedetection.ipynb`
   - Run the webcam detection cell
   - The program will open your webcam and start detecting emotions in real-time

## 🧠 Model Architecture
The CNN model architecture includes:
- Convolutional layers for feature extraction
- MaxPooling layers for downsampling
- Dropout layers for regularization
- Dense layers for classification
- Output layer with 7 units (one for each emotion)

## 📊 Emotion Classes
| Label | Emotion    |
|-------|------------|
| 0     | Angry      |
| 1     | Disgust    |
| 2     | Fear       |
| 3     | Happy      |
| 4     | Neutral    |
| 5     | Sad        |
| 6     | Surprise   |

## 📝 Notes
- The project uses Haar cascades for face detection from OpenCV's pre-trained models
- The model expects 48x48 grayscale face images for emotion classification
- A working webcam is required for real-time detection

## 📜 License
This project is open-source and available under the MIT License.

## 🙏 Acknowledgments
- FER-2013 dataset creators
- OpenCV community for face detection cascades
- TensorFlow/Keras for deep learning framework