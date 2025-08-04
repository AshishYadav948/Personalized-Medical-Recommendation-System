# 🧠 Personalized Medical Recommendation System with Machine Learning

Welcome to our cutting-edge **Personalized Medical Recommendation System**, a powerful platform designed to assist users in understanding and managing their health. Leveraging the capabilities of **machine learning**, our system analyzes user-input symptoms to predict potential diseases accurately.

---

## 🚀 Features

- **User-Friendly Interface**  
  An intuitive HTML-based interface (via Flask) lets users input their symptoms seamlessly.

- **Advanced Machine Learning Models**  
  Utilizes pre-trained ML models (`svc.pkl`) to predict diseases based on user symptoms.

- **Tailored Health Recommendations**  
  Provides personalized suggestions:
  - Top 5 medicines
  - Diet and workout plans
  - Doctor prescription references

- **Web Application**  
  Built with **Flask**, allowing real-time symptom input and instant disease prediction via a responsive web app.

- **Privacy & Security**  
  User data is handled securely, ensuring confidentiality.

- **Continuous Learning**  
  The model can be retrained and improved as new data becomes available.

---

## 🗂 Project Structure

Medicine_Recommendation_System/
│
├── data/ # All CSVs for symptoms, medications, diets, etc.
│ ├── description.csv
│ ├── symptoms_df.csv
│ ├── medications.csv
│ └── ...
│
├── static/ # Static assets (images, CSS, etc.)
│ └── img.png
│
├── templates/ # HTML templates for web pages
│ ├── index.html
│ ├── contact.html
│ └── ...
│
├── notebooks/ # Jupyter Notebooks (exploration & training)
│ └── Medicine_Recommendation_System.ipynb
│
├── src/ # Source code for Flask app
│ └── main.py
│
__
│ └── README.md
│
└── results/


