# 🖼️ Image Forgery Detection System

## 📌 Project Overview

The **Image Forgery Detection System** is a computer vision–based web application designed to analyze digital images and identify signs of tampering or manipulation. In an era where digital images are widely used as evidence in journalism, social media, forensics, and legal investigations, detecting forged or altered images has become critically important.

This project focuses on **passive image forensics**, meaning it does **not** require any watermark or prior information about the image. Instead, it analyzes intrinsic image characteristics such as compression artifacts, noise patterns, and edge inconsistencies to determine whether an image has potentially been manipulated.

The application is implemented as a **Flask web app**, allowing users to upload images via a browser and receive forgery analysis results interactively.

---

## 🎯 Objectives of the Project

* Detect whether an image is **authentic or potentially forged**
* Analyze images using **Error Level Analysis (ELA)** and other visual cues
* Provide a **user-friendly web interface** for uploading and analyzing images
* Generate **visual and/or report-based outputs** for analysis results
* Demonstrate practical application of **digital image forensics** concepts

---

## 🧠 Core Concepts Used

### 1. Digital Image Forensics

Digital image forensics deals with identifying the history and authenticity of digital images. This project falls under **passive forensics**, where the image itself is analyzed without relying on embedded metadata or watermarks.

### 2. Error Level Analysis (ELA)

ELA works on the principle that when a JPEG image is recompressed, areas that were altered separately often show **different compression error levels** compared to the rest of the image. These differences can highlight suspicious regions.

### 3. Noise & Edge Inconsistencies

* Forged regions often have **different noise patterns**
* Edge sharpness or blur inconsistencies can indicate splicing

---

## 🧩 Technologies & Libraries Used

### Programming Language

* **Python 3.10**

### Web Framework

* **Flask** – lightweight Python web framework

### Image Processing Libraries

* **OpenCV (cv2)** – image manipulation and analysis
* **Pillow (PIL)** – image loading and saving
* **scikit-image** – advanced image processing utilities
* **NumPy** – numerical computations on image arrays

### Reporting

* **ReportLab** – generating PDF-based analysis reports

### Optional (Advanced Feature)

* **face_recognition** – used for face-based analysis (requires special Windows handling)

---

## 📁 Project Structure

```text
image_forgery_detection-main/
│
├── app.py                  # Main Flask application
├── image_processing.py     # Core image forgery detection logic
├── templates/              # HTML templates (frontend)
│   └── index.html
├── static/                 # Static assets (CSS, images)
├── uploads/                # Uploaded input images
├── results/                # Generated output images / reports
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---

## ⚙️ How the Project Works (Internal Flow)

### Step 1: Image Upload

* User uploads an image through the web interface
* Flask saves the image to the `uploads/` directory

### Step 2: Preprocessing

* Image is resized and converted to required formats
* Color space transformations may be applied

### Step 3: Forgery Analysis

The uploaded image is passed through one or more analysis modules:

* **ELA (Error Level Analysis)**
* **Noise pattern inspection**
* **Edge and compression inconsistency checks**

Each module highlights suspicious regions or generates numerical indicators.

### Step 4: Result Generation

* Processed images are saved to the `results/` directory
* Optional PDF reports are generated using ReportLab

### Step 5: Output Display

* Results are displayed on the web interface
* User can visually inspect forgery indicators

---

## 🚀 How to Run the Project (Detailed)

### ✅ Prerequisites

* Windows 10 / 11 (64-bit)
* Python **3.10** installed and added to PATH
* Internet connection (for dependency installation)

Verify Python:

```powershell
python --version
```

---

### 🔹 Step 1: Create Virtual Environment

```powershell
py -m venv venv
```

Activate it:

```powershell
venv\Scripts\activate
```

You should see `(venv)` in the terminal.

---

### 🔹 Step 2: Install Core Dependencies

```powershell
pip install numpy pillow opencv-python scikit-image flask reportlab
```

---

### 🔹 Step 3: (Optional) Install Face Recognition Module (Windows-safe)

Because `face_recognition` depends on `dlib` (C++), Windows requires a special approach:

```powershell
pip install dlib-bin==19.24.2
pip install face-recognition==1.3.0 --no-deps
pip install face-recognition-models
```

> ⚠️ This step is optional and can be skipped if face-based analysis is not required.

---

### 🔹 Step 4: Run the Application

```powershell
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000/
```

---

## 🧪 Example Use Case

1. Upload a JPEG image
2. System performs ELA and forgery analysis
3. Suspicious regions are highlighted
4. User reviews results visually or via report

---

## ⚠️ Limitations

* Cannot guarantee 100% accuracy
* Works best with JPEG images
* Heavy compression may reduce detection quality
* Face recognition is platform-dependent

---

## 🔮 Future Enhancements

* Deep learning–based forgery detection
* Support for video forgery detection
* GPU acceleration
* Enhanced UI/UX
* Cloud deployment

---

## 🎓 Academic Relevance

This project is suitable for:

* Final year engineering projects
* Digital forensics demonstrations
* Computer vision coursework
* Research prototyping

---

## 👨‍💻 Author Notes

This project demonstrates practical challenges in real-world Python environments (especially on Windows) and showcases how classical image processing techniques can still play a vital role in digital forensics.

---

## ✅ Conclusion

The Image Forgery Detection System provides a hands-on implementation of digital image forensics using Python. By combining theory with practical analysis tools, the project offers both educational value and real-world applicability.

---

**End of README**
