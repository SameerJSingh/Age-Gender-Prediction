# Age and Gender Prediction System 🎯

## 📌 Project Overview

The **Age and Gender Prediction System** is a computer vision-based application developed using Python, OpenCV, and Deep Learning. It detects human faces from live webcam feeds or uploaded images and predicts the estimated age group and gender of the detected faces.

The application provides a simple graphical user interface (GUI) built using Tkinter, allowing users to choose between real-time face prediction and image-based prediction.

## ✨ Features

- **Real-Time Face Detection:** Detects human faces through a webcam.
- **Age Prediction:** Estimates the age group of detected faces using a pre-trained deep learning model.
- **Gender Prediction:** Predicts the gender category (Male/Female).
- **Photo Prediction:** Allows users to upload images in JPG, JPEG, and PNG formats.
- **Multiple Face Detection:** Detects and predicts age and gender for multiple faces in a single image.
- **Graphical User Interface:** Provides an interactive interface using Tkinter.
- **Face Bounding Boxes:** Highlights detected faces with rectangular bounding boxes and displays prediction results.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Face detection and image processing |
| OpenCV DNN | Deep learning model inference |
| Tkinter | Graphical User Interface |
| Pillow (PIL) | Image loading and processing |
| NumPy | Numerical operations (used internally by OpenCV) |
| Pre-trained Caffe Models | Age and gender prediction |

## 🧠 Deep Learning Models

This project uses pre-trained deep learning models through OpenCV's DNN module.

### 1. Face Detection Model
- `opencv_face_detector.pbtxt`
- `opencv_face_detector_uint8.pb`

These models detect faces in images and webcam frames and generate bounding box coordinates.

### 2. Age Prediction Model
- `age_deploy.prototxt`
- `age_net.caffemodel`

The age prediction model estimates the age group of a detected face.

**Age Categories:**
- 0–2
- 4–6
- 8–12
- 15–20
- 20–25
- 25–32
- 32–38
- 38–43
- 48–53
- 60–100

### 3. Gender Prediction Model
- `gender_deploy.prototxt`
- `gender_net.caffemodel`

The gender prediction model classifies detected faces into two categories:
- Male
- Female

## ⚙️ Project Workflow

1. Launch the application.
2. The Tkinter GUI displays two prediction options:
   - Face Prediction
   - Photo Prediction
3. Select the desired prediction mode.
4. The face detection model identifies faces in the input.
5. The detected face regions are extracted with additional padding.
6. The extracted face images are converted into blobs of size 227 × 227.
7. The gender and age prediction models process the face blobs.
8. The predicted gender and estimated age group are displayed on the image or webcam feed.

## 📂 Project Structure

```text
Age-Gender-Prediction/
│
├── last.py
│
├── opencv_face_detector.pbtxt
├── opencv_face_detector_uint8.pb
│
├── age_deploy.prototxt
├── age_net.caffemodel
│
├── gender_deploy.prototxt
├── gender_net.caffemodel
│
├── OIP.jpg
│
├── requirements.txt
│
└── README.md
```

*Note: `last.py` represents your Python application file. Update the filename if your actual Python script has a different name.*

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/SameerJSingh/Age-Gender-Prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Age-Gender-Prediction
```

### Step 3: Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment on Windows:

```powershell
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install opencv-python pillow
```

Tkinter is generally included with standard Windows Python installations.

### Step 5: Configure Image Path

Update the background image path and model directory in the Python code according to your local project location.

For example:

```python
base_path = os.path.dirname(os.path.abspath(__file__))
```

Make sure all the model files and the background image are available in the project directory.

### Step 6: Run the Application

```bash
python last.py
```

## 🚀 How to Use

### Option 1: Real-Time Face Prediction

1. Click on the **Face Prediction** button.
2. Allow webcam access.
3. The application detects faces in real time.
4. Estimated age group and predicted gender appear above the detected faces.
5. Press `Q` to stop webcam prediction.

### Option 2: Photo Prediction

1. Click on the **Photo Prediction** button.
2. Select an image from your computer.
3. The application detects all available faces.
4. Estimated age group and predicted gender are displayed on the image.
5. Close the OpenCV image window when finished.

## 📸 Application Screenshots

Add your actual project screenshots here.

```markdown
![Home Screen](screenshots/home.png)

![Real-Time Prediction](screenshots/face_prediction.png)

![Photo Prediction](screenshots/photo_prediction.png)
```

## ⚠️ Important Notes

- The application requires a working webcam for real-time prediction.
- Age predictions are estimates and may not represent the person's actual age.
- Prediction performance may vary depending on lighting conditions, image quality, face angle, and model limitations.
- The project uses pre-trained models and does not train a new model from scratch.
- Make sure all required model files are available before running the application.

## 🔮 Future Improvements

- Improve prediction accuracy using modern deep learning architectures.
- Integrate a database to store prediction history.
- Add a user authentication system.
- Develop a web-based interface for remote access.
- Improve the GUI design and user experience.
- Add support for additional image formats.

## 👨‍💻 Author

**Sameer Singh**

- GitHub: [SameerJSingh](https://github.com/SameerJSingh)

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub!

---

*Developed using Python, OpenCV, Tkinter, and Deep Learning.*
