# 🌾 SmartAgro - Smart Agriculture Mobile App

SmartAgro is a Flutter-based mobile application designed to empower farmers with real-time farm monitoring and plant disease detection using deep learning. By combining IoT data, a user-friendly interface, and powerful image analysis models, SmartFarming aims to increase productivity and reduce losses in agriculture.

## 📱 Features

- 📷 **Plant Disease Detection**  
  Upload or capture images of crops to detect diseases using a trained deep learning model.

- 🌡️ **Farm Monitoring** *(with IoT integration)*  
  View real-time data on temperature, humidity, and soil moisture.

- 🗺️ **Field Management**  
  Register and manage multiple farm .

- 🔔 **Smart Alerts**  
  Get notified of disease risks or abnormal conditions based on sensor data or model predictions.

- 🧠 **Offline Inference**  
  Model inference can be run locally on the device (TensorFlow Lite), ensuring accessibility without internet.

## 🤖 AI Model

The plant disease detection is powered by a Convolutional Neural Network (CNN) trained on a dataset of leaf images. The model is converted to TensorFlow Lite and integrated into the Flutter app.


## 🛠️ Tech Stack

- **Frontend**: Flutter (Dart)
- **AI Model**: TensorFlow (converted to TFLite)
- **Backend (optional)**: Node.js 
- **Cloud (optional)**: Cloudinary (for image storage)
- **Database**: MongoDB

