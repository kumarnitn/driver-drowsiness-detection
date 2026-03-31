# 🚗 Driver Drowsiness Detection System

> 🧠 Real-time fatigue detection using Computer Vision
> ⚡ Lightweight | 🎯 Accurate | 🔍 Interpretable

---

## 📌 Overview

This project detects **driver drowsiness in real-time** using facial analysis.
It monitors **eye closure** and **yawning patterns** from video input and alerts when fatigue is detected.

👉 Built using **classical computer vision techniques** (no heavy deep learning required).

---

## 🎥 Demo

📹 *Add your demo video here (very important for impact)*

```md
![Demo](videos/demo.gif)
```

---

## 🧠 How It Works

```
Input (Video/Image)
        ↓
Face Detection (dlib)
        ↓
Facial Landmarks (68 points)
        ↓
Eye & Mouth Extraction
        ↓
EAR & MAR Calculation
        ↓
Temporal Analysis
        ↓
Drowsiness Alert 🚨
```

---

## 🔍 Key Concepts

### 👁️ Eye Aspect Ratio (EAR)

* Detects eye closure
* Low EAR → Eyes closed

### 😮 Mouth Aspect Ratio (MAR)

* Detects yawning
* High MAR → Yawning

---

## ⚙️ Tech Stack

* 🐍 Python
* 📸 OpenCV
* 🧠 dlib
* 🔢 NumPy & SciPy
* 📓 Jupyter / Colab

---

## 🚀 Features

✅ Real-time face detection
✅ Eye & mouth tracking
✅ Drowsiness detection using EAR
✅ Yawning detection using MAR
✅ Frame-based analysis (reduces false alarms)
✅ Lightweight (runs on CPU)

---

## 📂 Project Structure

```
driver-drowsiness-detection/
│
├── computer_vision.ipynb
├── requirements.txt
├── README.md
├── images/
├── videos/
└── outputs/
```

---

## 🛠️ Installation

```bash
git clone https://github.com/your-username/driver-drowsiness-detection.git
cd driver-drowsiness-detection
pip install -r requirements.txt
```

---

## ▶️ Usage

### Run Notebook:

```bash
jupyter notebook computer_vision.ipynb
```

### OR Run Script:

```bash
python app.py
```

---

## 📊 Sample Output

👉 Add screenshots here

```md
![Output](images/output1.png)
```

---

## ⚠️ Limitations

* Sensitive to lighting conditions
* Requires clear frontal face
* Not robust with sunglasses
* Rule-based (not deep learning)

---

## 🚀 Future Improvements

* 🔥 Deep learning integration (CNN/LSTM)
* 🔊 Audio alert system
* 📱 Mobile deployment
* 📊 Real-time dashboard

---

## 🎯 Applications

* 🚘 Driver monitoring systems
* 🚚 Fleet management
* 🛣️ Road safety solutions

---

## 🧠 What I Learned

* Building real-time CV systems
* Facial landmark detection
* Importance of temporal analysis
* Handling real-world constraints

---

## 💬 Interview Summary

> Built a real-time driver drowsiness detection system using facial landmarks. Used EAR and MAR to detect eye closure and yawning with temporal consistency to reduce false positives.

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork and improve 🚀

---

## 📜 License

This project is open-source under the MIT License

---

## ⭐ Show Your Support

If you like this project, give it a ⭐ on GitHub!

---
