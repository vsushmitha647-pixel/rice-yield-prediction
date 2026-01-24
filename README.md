# 🌾 Rice Yield Prediction System

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/framework-Flask-lightgrey.svg)](https://flask.palletsprojects.com/)
[![ML Library](https://img.shields.io/badge/library-Scikit--Learn-orange.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An end-to-end Machine Learning solution designed to predict rice yield based on environmental factors such as temperature and historical data. This project bridges the gap between complex data science and practical agricultural utility through a user-friendly web interface.

---

## 📝 Description

The **Rice Yield Prediction System** leverages historical agricultural data and climatic factors (specifically temperature) to provide accurate estimations of rice production. By analyzing patterns in the `crop_yield_with_temp.csv` dataset, the system uses a trained machine learning model to help farmers, researchers, and policymakers make informed decisions.

The project features a full-stack implementation:
1.  **Data Processing & Modeling**: A training pipeline that cleans data and exports a serialized model.
2.  **Backend**: A Flask-based API that handles user inputs and serves model predictions.
3.  **Frontend**: A clean, responsive HTML interface for real-time interaction.

---

## ✨ Features

-   **🔍 High Accuracy Predictions**: Utilizes optimized algorithms to predict yield based on temperature and other key variables.
-   **🌐 Web-Based Interface**: Easy-to-use GUI for entering parameters without needing to touch a single line of code.
-   **⚡ Real-time Inference**: Instantaneous results powered by a pre-trained `.pkl` model.
-   **📊 Automated Training Pipeline**: Includes a dedicated script (`train_model.py`) to retrain the model as new data arrives.
-   **🛠️ Robust Structure**: Organized following industry standards for ML-integrated web applications.

---

## 🛠️ Tech Stack

### Languages & Core Frameworks
| Technology | Description |
| :--- | :--- |
| <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="30" height="30"> **Python** | Primary programming language for ML and Backend. |
| <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/flask/flask-original.svg" width="30" height="30"> **Flask** | Lightweight WSGI web application framework. |
| <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" width="30" height="30"> **Pandas** | Data manipulation and analysis library. |

### Machine Learning & Tools
-   **Scikit-Learn**: For building and exporting the predictive model.
-   **NumPy**: For efficient numerical computations.
-   **Pickle**: For model serialization and persistence.
-   **HTML5/CSS3**: For the frontend user interface.

---

## 📸 Screenshots / Demo

### Web Dashboard
> *Placeholder: Add a screenshot of your `index.html` interface here.*
```markdown
![Dashboard UI](https://your-link-here.com/dashboard.png)
```

### Prediction Result
> *Placeholder: Add a screenshot of the prediction output here.*
```markdown
![Prediction Result](https://your-link-here.com/result.png)
```

---

## 📂 Project Structure

```bash
📦 rice-yield-prediction
├─ app.py                   # Flask server handling routing and prediction logic
├─ crop_yield_with_temp.csv # Historical dataset containing temperature and yield info
├─ model
│  └─ rice_yield_model.pkl  # The serialized, pre-trained ML model
├─ online predictor.txt     # Information/URL for the deployed version
├─ requirements.txt         # List of Python dependencies
├─ templates
│  └─ index.html            # Main UI for the web application
└─ train_model.py           # Script to process data and train the ML model
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher installed on your system.

### Installation & Setup

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/pranavb200/rice-yield-prediction.git
    cd rice-yield-prediction
    ```

2.  **Create a Virtual Environment**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Train the Model (Optional)**
    If you want to regenerate the model file:
    ```bash
    python train_model.py
    ```

5.  **Run the Application**
    ```bash
    python app.py
    ```
    Open `http://127.0.0.1:5000/` in your browser to view the app!

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information (if applicable).

---

## 📞 Contact & Support

**Pranav B** - [GitHub Profile](https://github.com/pranavb200)

- **Report a Bug**: [Open an Issue](https://github.com/pranavb200/rice-yield-prediction/issues)
- **Request a Feature**: [Open an Issue](https://github.com/pranavb200/rice-yield-prediction/issues)

---

## 🌟 Acknowledgements

- Scikit-learn documentation for ML implementation.
- Flask community for the robust web framework.
- Dataset contributors for providing the historical agricultural data.

---
Developed with ❤️ by [Pranav B](https://github.com/pranavb200)
