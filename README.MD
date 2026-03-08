# 🌿 Plant Disease Detection System using Deep Learning

A **Deep Learning based Web Application** that detects plant diseases from leaf images.  
The system allows users to upload a plant leaf image and predicts the disease using **MobileNetV2** or **InceptionV3** models.

This project is built using **Flask, TensorFlow, and Deep Learning models** to help farmers and agricultural researchers quickly identify plant diseases.

---

## 🚀 Project Overview

Plant diseases can significantly reduce crop production.  
This project provides an **AI-powered solution** to detect diseases early by analyzing plant leaf images.

Users can:

✔ Upload a leaf image  
✔ Select the prediction model  
✔ Get disease prediction instantly  
✔ View disease details and solutions  

The application is built as a **web interface using Flask**.

---

## 🧠 Deep Learning Models Used

The system uses two powerful CNN models:

🔹 **MobileNetV2**  
- Lightweight model  
- Faster predictions  
- Suitable for real-time applications

🔹 **InceptionV3**  
- Deeper architecture  
- Higher accuracy  
- Better feature extraction

Users can **choose the model during prediction**.

---

## 🌱 Supported Plant Diseases

The system detects diseases from multiple plants including:

- 🍎 Apple
- 🍇 Grape
- 🍅 Tomato
- 🌽 Corn
- 🍑 Peach
- 🍓 Strawberry
- 🫐 Blueberry
- 🍊 Orange
- 🫑 Pepper
- 🥔 Potato
- 🌿 Soybean
- 🌱 Raspberry
- 🌿 Squash
- 🍒 Cherry

Each prediction also provides **disease description and treatment suggestions**.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|--------|
| **Python** | Programming Language |
| **Flask** | Web Framework |
| **TensorFlow / Keras** | Deep Learning Models |
| **HTML** | Frontend Structure |
| **CSS** | Styling |
| **NumPy** | Numerical Computation |
| **Pillow (PIL)** | Image Processing |

---

## 📂 Project Structure

```
plant-disease-detection/
│
├── static/
│   ├── css/
│   ├── images/
│   └── tests/           # Uploaded images
│
├── templates/
│   ├── first.html
│   ├── login.html
│   ├── index.html
│   ├── result.html
│   ├── graph.html
│   ├── chart.html
│   └── performance.html
│
├── MobileNetV2_plants.h5
├── InceptionV3_plants.h5
│
├── disease.py           # Disease dictionary and information
├── app.py               # Flask main application
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

Follow these steps to run the project locally.

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/plant-disease-detection.git
cd plant-disease-detection
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**Mac/Linux**

```bash
source .venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Add the Model Files

Place the following files in the project folder:

```
MobileNetV2_plants.h5
InceptionV3_plants.h5
```

---

### 5️⃣ Run the Flask Application

```bash
python app.py
```

---

### 6️⃣ Open in Browser

Go to:

```
http://127.0.0.1:5003
```

---

## 📸 How It Works

1️⃣ User uploads a plant leaf image  
2️⃣ Selects a prediction model (MobileNetV2 / InceptionV3)  
3️⃣ Image is preprocessed  
4️⃣ Deep learning model predicts the disease  
5️⃣ Disease information and treatment is displayed  

---

## 🎯 Features

✨ Upload plant leaf image  
✨ Choose between two deep learning models  
✨ Fast and accurate predictions  
✨ Clean and simple user interface  
✨ Disease details and treatment suggestions  
✨ Web-based system using Flask  

---

## 📊 Model Performance

| Model | Description |
|------|-------------|
| MobileNetV2 | Lightweight and faster |
| InceptionV3 | Higher accuracy and deeper architecture |

Performance graphs and charts are included in the project interface.

---

## 🔮 Future Improvements

- 📱 Mobile application version  
- 🌍 Multi-language support  
- ☁ Cloud deployment  
- 📷 Real-time camera detection  
- 🤖 More advanced AI models

---

## 👨‍💻 Author

**Vinod Kumar**

🎓 MCA Student  
🏫 Aurora Deemed to be University  

Interested in:

- Artificial Intelligence
- Deep Learning
- Data Science
- Web Development

---

## ⭐ Support

If you like this project:

⭐ Star this repository  
🍴 Fork the project  
📢 Share with others

---

## 📜 License

This project is developed for **educational and research purposes**.