VitaFit – Vitamin Deficiency Detection System

VitaFit is a deep learning–based web application that analyzes images of visible physical symptoms to predict potential 
vitamin deficiencies. Using a Convolutional Neural Network (CNN) model, the system identifies 
specific deficiencies or determines if no deficiency is present.

🔍 How It Works
The user uploads an image showing visible symptoms (e.g., skin, nails, lips, eyes).
The trained CNN model processes the image.

The system predicts:
The most likely vitamin deficiency, or
That no deficiency is detected.
The prediction is then displayed through the web interface along with relevant treatment information.

🧠 Model Training

train.py
Contains the training code for the Convolutional Neural Network (CNN) model used for image classification and prediction.
The model is trained on a labeled dataset of symptom images corresponding to different vitamin deficiencies.

🌐 Web Interface

index.html
Front page of the web application where users can upload images.

treatments.html
Displays detailed treatment recommendations based on the predicted deficiency.

📁 Repository Notes
This repository includes only the key programming components:
Model training code
Core frontend pages

The following are not included:
Dataset used for training
Pre-trained model files
Static assets (backgrounds, images, styling resources)
Complete backend structure

⚠ Disclaimer
VitaFit is intended for educational and research purposes only. It does not replace professional medical diagnosis. 
Users should consult qualified healthcare professionals for accurate medical advice.
