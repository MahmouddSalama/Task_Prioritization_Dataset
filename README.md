# Task Prioritization System 🚀

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-Web%20Framework-success)](https://flask.palletsprojects.com/)

An intelligent task management and prioritization system powered by Machine Learning. This project analyzes task attributes like deadlines, types, and completion status to predict and assign priority levels, helping teams focus on what matters most.

---

## 📖 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [API Documentation](#-api-documentation)
- [Visual Showcase](#-visual-showcase)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features
- **Smart Prioritization**: ML-powered ranking based on urgency and deadlines.
- **RESTful API**: Easily integrate task prioritization into other applications.
- **Data Visualization**: Built-in insights for task distribution and model metrics.
- **Automated Score Calculation**: Dynamic "Urgency Score" calculation based on real-time data.

---

## 🛠 Tech Stack
- **Language**: Python 🐍
- **Web Framework**: Flask 🌐
- **Machine Learning**: Scikit-Learn, RandomForest 🤖
- **Data Manipulation**: Pandas, Numpy 📊
- **Visualization**: Matplotlib, Seaborn 📉
- **Deployment/Serialization**: Joblib 📦

---

## 📂 Project Structure
```text
Task_Prioritization_Dataset/
├── api/
│   ├── api.py                  # Flask API implementation
│   └── api example.json        # Sample API request payload
├── data/
│   └── Task_Prioritization_Dataset.csv # Raw dataset
├── weights/                    # Saved ML models and encoders
├── employee management(...)/   # Screenshots and documentation assets
├── videos/                     # Demo and walkthrough videos
├── model1.ipynb                # ML research and training notebook
├── requirements.txt            # Project dependencies
└── README.md                   # This file
```

---

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/MahmouddSalama/Task_Prioritization_Dataset.git
   cd Task_Prioritization_Dataset
   ```

2. **Set up a virtual environment (optional but recommended)**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## 💻 Usage

### Machine Learning Research
You can explore the data analysis and model training in the Jupyter notebook:
```bash
jupyter notebook model1.ipynb
```

### Running the API
Start the Flask server to enable prioritization endpoints:
```bash
python api/api.py
```
The server will start at `http://127.0.0.1:5000`.

---

## 🌐 API Documentation

### Prioritize Tasks
**Endpoint**: `POST /prioritize-tasks`

**Sample Request**:
```json
{
  "tasks": [
    {
      "task_name": "Review Design",
      "Deadline": "2025-01-30 10:00",
      "Task_Type": "Review",
      "Completion_Status": "Pending"
    },
    {
      "task_name": "Fix Bug",
      "Deadline": "2025-01-28 09:00",
      "Task_Type": "Bugfix",
      "Completion_Status": "In Progress"
    }
  ]
}
```

**Sample Response**:
```json
{
  "prioritized_tasks": [
    {
      "task_name": "Fix Bug",
      "Deadline": "2025-01-28 09:00",
      "Predicted_Priority": 1,
      "task_score": "high",
      "Time_Remaining": "24h 0m"
    }
  ]
}
```

---

## 🖼 Visual Showcase

### Data Reading & Analysis
![Data Reading](https://github.com/MahmouddSalama/Task_Prioritization_Dataset/blob/main/employee%20management(Task_Prioritization_Dataset)/data%20reading.png?raw=true)

### Preprocessing & Visualization
![Visualization](https://github.com/MahmouddSalama/Task_Prioritization_Dataset/blob/main/employee%20management(Task_Prioritization_Dataset)/data%20%20visulization%20.png?raw=true)

### Model Training & Report
![Model Report](https://github.com/MahmouddSalama/Task_Prioritization_Dataset/blob/main/employee%20management(Task_Prioritization_Dataset)/classification%20report.png?raw=true)

### API in Action
![API Endpoint](https://github.com/MahmouddSalama/Task_Prioritization_Dataset/blob/main/employee%20management(Task_Prioritization_Dataset)/api%20endpoint.png?raw=true)

---

## 🤝 Contributing
Contributions are welcome! If you'd like to improve the model or add new features, please:
1. Fork the project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.

---

## 👨‍💻 Developer
**Mahmoud Salama**
- GitHub: [@MahmouddSalama](https://github.com/MahmouddSalama)
