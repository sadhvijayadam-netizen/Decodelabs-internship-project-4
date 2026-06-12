# Decodelabs-internship-project-4


# 📝 Text Recognition Using Python and OCR

## 🚀 Project Overview

This project is a simple **Optical Character Recognition (OCR)** application built using **Python**, **OpenCV**, and **Tesseract OCR**. It reads text from an image file, processes the image by converting it to grayscale, and extracts the text content automatically.

The project demonstrates how computer vision and OCR technologies can be combined to convert image-based text into editable digital text.

---

## ✨ Features

✅ Read text from image files  
✅ Convert images to grayscale for better accuracy  
✅ Extract text using Tesseract OCR  
✅ Simple and beginner-friendly implementation  
✅ Supports printed text recognition  
✅ Fast and efficient text extraction

---

## 🛠️ Technologies Used

- 🐍 Python
- 📷 OpenCV
- 🔍 Pytesseract
- 🤖 Tesseract OCR Engine

---

## 📂 Project Structure

```text
Text-Recognition-Project/
│
├── text_recognition.py
├── sample.png
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone <repository-url>
cd Text-Recognition-Project
```

### 2️⃣ Install Required Libraries

```bash
pip install opencv-python
pip install pytesseract
```

Or install using:

```bash
pip install -r requirements.txt
```

---

## 🔍 Install Tesseract OCR

### Windows

Download and install Tesseract OCR from:

https://github.com/tesseract-ocr/tesseract

After installation, update the Tesseract path in the code:

```python
pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"
```

### Linux

```bash
sudo apt install tesseract-ocr
```

### macOS

```bash
brew install tesseract
```

---

## ▶️ How It Works

### Step 1
Load the input image using OpenCV 📷

### Step 2
Convert the image to grayscale 🔄

### Step 3
Extract text using Tesseract OCR 🔍

### Step 4
Display the recognized text on the console 📝

---

## ▶️ Run the Project

```bash
python text_recognition.py
```

---

## 📸 Sample Input

Image (`sample.png`):

```text
HELLO WORLD
WELCOME TO OCR
```

---

## 📄 Sample Output

```text
===== RECOGNIZED TEXT =====

HELLO WORLD
WELCOME TO OCR
```

---

## 🎯 Applications

📄 Document Digitization

🧾 Invoice Processing

🏢 Office Automation

📚 Educational Tools

🪪 ID Card Information Extraction

♿ Accessibility Solutions

📦 Data Entry Automation

---

## 📈 Future Enhancements

🌍 Multi-language Text Recognition

🎥 Real-Time OCR using Webcam

📄 PDF Text Extraction

☁️ Cloud Deployment

🤖 Deep Learning-Based OCR Models

📊 Export Results to Excel or PDF

---

## 🤝 Contribution

Contributions are welcome!

1️⃣ Fork the repository  
2️⃣ Create a new branch  
3️⃣ Make improvements  
4️⃣ Commit changes  
5️⃣ Submit a Pull Request 🚀

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Developed with ❤️ using Python, OpenCV, and Tesseract OCR.

⭐ If you found this project useful, consider giving it a star on GitHub!
