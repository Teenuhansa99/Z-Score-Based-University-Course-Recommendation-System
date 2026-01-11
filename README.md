# 🎓 Z-Score Based University Course Recommendation System  

## 📌 Purpose

This project provides intelligent and personalized university course recommendations to students based on their **Z-score, academic stream, and preferences**.
It uses machine learning to help students choose degree programs that best match their academic performance and career goals.

The system is designed to support data-driven decision making in the university admission process and reduce the risk of students selecting unsuitable courses.

---

## ✨ Features

- **Personalized Recommendations**: Get course suggestions based on Z-score and stream.
- **Machine Learning Model**: Uses trained models for accurate predictions.
- **Web Interface**: User-friendly Flask-based web app.
- **Data Visualization**: Interactive UI for better user experience.
- **Testing Suite**: Comprehensive tests for reliability.

---

## 🛠 Tech Stack & Tools

| Layer                 | Tools Used                                                       |
| --------------------- | ---------------------------------------------------------------- |
| 🎯 Project Management | Trello (task tracking)                                           |
| 🎨 UI / UX Design     | Figma (wireframes & prototype), Photoshop                        |
| 🧠 Machine Learning   | Google Colab / Jupyter Notebook                                  |
| 🌐 Front-End          | HTML, CSS, JavaScript, React JS                                  |
| 🖥 Back-End           | Flask (Python REST API)                                          |
| 🗃 Database           | SQLite, MongoDB (PyMongo), MySQL (PyMySQL), Firebase Realtime DB |
| 🔐 Authentication     | JWT, Clerk, Firebase Authentication                              |
| 🔌 API Testing        | Postman                                                          |
| ✅ Testing             | PyTest / Playwright                                              |
| ☁ Deployment          | AWS / Azure / Google Cloud                                       |
| 🧱 Server & Security  | NGINX (load balancing & security)                                |

---

## 🧠 Machine Learning Model

The system uses a trained ML model that learns from:

* Past university admission data
* Z-scores
* Academic streams
* Course cut-off values

It predicts the most suitable degree programs for each student.

---

## 📂 System Architecture

* **Frontend** → React / HTML UI
* **Backend** → Flask REST API
* **ML Model** → Python (Colab / Jupyter)
* **Database** → Stores users, scores, and predictions

---

## 🚀 How to Run

1. Clone the repository
2. Install backend dependencies
3. Run the Flask API
4. Start the frontend
5. Access the system through browser

---

## 📁 Project Structure

```
Z-score-based_university_course_recommendation-system-main/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── dataset/               # Data files
│   ├── combined_cutoff_marks_2019_2024.csv
│   └── year/
├── model/                 # Machine learning model
│   └── train-model.py
├── predictor/             # Prediction scripts
│   └── predict-model.py
├── static/                # Static files (CSS, JS, images)
├── templates/             # HTML templates
│   └── index.html
├── testing/               # Test files
│   └── test_app.py
└── README.md              # This file
---

## 🤝 Contributing

1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes.
4. Commit your changes (`git commit -am 'Add new feature'`).
5. Push to the branch (`git push origin feature-branch`).
6. Create a Pull Request.

---

## 📄 License

This project is created for academic and learning purposes.

---


