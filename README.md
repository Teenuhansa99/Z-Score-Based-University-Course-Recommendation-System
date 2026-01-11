# 🎓 Z-score-Based University Course Recommendation System  
### 👥 Team Name: *Score Sensors*

## 📌 Purpose

This project aims to provide intelligent and personalized *university course recommendations* to students based on their *Z-score, **stream, and **preferences*. By leveraging machine learning, the system enhances the university application process and helps students make informed academic decisions aligned with their performance and goals.

---

## ✨ Features

- **Personalized Recommendations**: Get course suggestions based on Z-score and stream.
- **Machine Learning Model**: Uses trained models for accurate predictions.
- **Web Interface**: User-friendly Flask-based web app.
- **Data Visualization**: Interactive UI for better user experience.
- **Testing Suite**: Comprehensive tests for reliability.

---

## 🛠 Tech Stack & Tools

| Layer                       | Tools Using                                                                        |
|-----------------------------|------------------------------------------------------------------------------------|
| 🎯 *Project Management*    | Trello for task tracking and team collaboration                                     |
| 🎨 *UI/UX Design*          | Figma / Photoshop (Wireframes) <br> Figma (Prototype)                               |
| 🧠 *Machine Learning Model*| Google Colab (recommended) / Jupyter Notebook                                       |
| 🌐 *Front-End*             | Flask (HTML, CSS, JS) <br> React JS for dynamic UI                                  |
| 🖥 *Back-End*               | Flask (Python-based REST API)                                                       |
| 🗃 *Database Options*       | SQLite (local) <br> PyMongo (MongoDB cloud) <br> PyMySQL <br> Firebase Realtime DB  |
| 🔐 *Authentication*        | JWT (session management) <br> Clerk (email verification) <br> Firebase Auth         |
| 🔌 *API Testing*           | Postman                                                                             |
| ✅ *QA Testing*            | Playwright (recommended) / PyTest                                                   |
| ☁ *Deployment*             | AWS / Azure / Google Cloud (via Terraform)                                          |
| 🧱 *Load Balancer*         | NGINX (for performance and brute-force attack protection)                           |

---

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/Z-score-based_university_course_recommendation-system.git
   cd Z-score-based_university_course_recommendation-system-main
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   python app.py
   ```

4. **Access the app**:
   Open your browser and go to `http://localhost:5000`

---

## 📖 Usage

1. Enter your Z-score and stream.
2. Select your preferences.
3. Get personalized course recommendations.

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
```

---

## 👥 Team Members – Score Sensors

| Student ID     | Name                         |
|----------------|------------------------------|
| 22UG1-0392     | K.G.V.T. Gamage              |
| 22UG1-0542     | Y.I. Samarawickrama          |
| 22UG1-0016     | K.G.T. Hashitha              |
| 22UG1-0251     | S.K.P. Sanka                 |
| 22UG1-0253     | J.K.R. Madhawa               |
| 22UG1-0379     | G.K.S. Fernando              |
| 22UG1-0331     | R.M.H.N. Rathnayaka          |
| 22UG1-0885     | T.M.H.M. Indrajith           |
| 22UG1-0230     | H.M.S.S.B. Herath            |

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

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Contact

For questions or suggestions, please contact the team members listed above.
