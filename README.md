🧠 Brain Tumor MRI Image Classification
A Deep Learning–Powered Medical Imaging Web App

This project is a Streamlit-based web application that classifies brain MRI scans into different tumor types using a fine-tuned MobileNetV2 deep learning model.
The goal is to support early tumor detection and assist healthcare workflows through automated image analysis.

⭐ Features

📤 Upload MRI images (JPG/PNG)

🧠 AI-powered classification using MobileNetV2

📊 Confidence scores & probability visualization

⚡ Real-time predictions through Streamlit UI

🏥 Works with 4 tumor classes:

Glioma

Meningioma

Pituitary

No Tumor

🔬 Project Overview

Early detection of brain tumors is crucial. This project uses transfer learning on MobileNetV2 to classify MRI images with high accuracy.
The interactive UI simplifies prediction, making it useful for students, researchers, and healthcare prototype applications.

🧠 Model Details
Attribute	Details
Architecture	MobileNetV2 (Transfer Learning)
Model File	MobileNetV2_best.pkl
Input Size	224 × 224 px
Training Framework	TensorFlow
Test Accuracy	~95%
🛠️ Tech Stack
Category	Tools
Language	Python
Frameworks	TensorFlow, Streamlit
Libraries	NumPy, Pillow, Matplotlib
Interface	Streamlit Web UI
Model Type	CNN (MobileNetV2)
📂 Project Structure
Brain_tumor_classification/
│── brain_data.py               # Main Streamlit application
│── MobileNetV2_best.pkl        # Trained deep learning model
│── README.md                   # Documentation
│── requirements.txt            # Dependencies (optional)
│── sample_images/              # Test images
│── .venv/                      # Virtual environment

⚙️ Installation & Setup
1️⃣ Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate

2️⃣ Install dependencies
pip install streamlit tensorflow pillow numpy matplotlib pickle-mixin

🚀 Running the Application

Start the Streamlit app with:

streamlit run brain_data.py


Streamlit will open at:

http://localhost:8501

📸 How It Works

Upload an MRI scan.

The image is resized to 224×224 and normalized.

The model predicts tumor type.

The app displays:

Predicted class

Confidence score

Bar chart of probabilities

🎯 Future Improvements

Add Grad-CAM heatmaps for visual explainability

Deploy on Streamlit Cloud

Add support for additional MRI datasets

Improve UI design

Add Docker image for deployment
