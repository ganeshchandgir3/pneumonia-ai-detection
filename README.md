# 🩺 Pneumonia AI Detection System

An AI-powered web application for assisting with chest X-ray classification. The system uses a deep learning model based on a fine-tuned VGG architecture to classify uploaded chest X-ray images into **Normal, Bacterial Pneumonia, or Viral Pneumonia**.

> **Academic project:** This application is intended for educational/research purposes and should not be treated as a medical diagnosis tool.

## ✨ Key Features

- Upload chest X-ray images for AI-based classification
- Three-class prediction:
  - Normal
  - Bacterial Pneumonia
  - Viral Pneumonia
- Confidence score for predictions
- User registration and login
- Password hashing
- Patient information management
- Prediction/history storage using SQLite
- Analytics dashboard
- Email integration
- CAPTCHA/reCAPTCHA verification
- Profile management
- Health-check endpoint for deployment testing
- Docker containerization
- Jenkins CI/CD pipeline configuration

## 🏗️ Architecture

```text
User
  │
  ▼
Web Interface (HTML/CSS/JavaScript)
  │
  ▼
Flask Application
  ├── Authentication & User Management
  ├── Patient Management
  ├── Image Upload
  ├── Prediction Service
  │       └── VGG-based TensorFlow/Keras Model
  ├── Analytics
  └── Email Integration
  │
  ▼
SQLite Database
```

## 🛠️ Technology Stack

| Area | Technologies |
|---|---|
| Language | Python |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Machine Learning | TensorFlow, Keras, VGG |
| Data/ML | NumPy, Scikit-learn |
| Database | SQLite, Flask-SQLAlchemy |
| Security | Werkzeug password hashing, environment variables, reCAPTCHA |
| Email | SMTP |
| Deployment | Docker, Gunicorn |
| CI/CD | Jenkins |

## 📁 Project Structure

```text
Pneumonia_Ai/
├── app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── model/
│   └── best_vgg_model.keras
├── templates/
├── static/
│   └── uploads/
└── instance/
    └── database.db
```

## ▶️ Local Setup

```bash
git clone <your-repository-url>
cd Pneumonia_Ai

python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate    # macOS/Linux

pip install -r requirements.txt
```

Create a `.env` file for secrets:

```env
SECRET_KEY=your-secret-key
GMAIL_USER=your-email
GMAIL_PASSWORD=your-app-password
RECAPTCHA_SITE_KEY=your-site-key
RECAPTCHA_SECRET_KEY=your-secret-key
```

Run:

```bash
python app.py
```

Open `http://127.0.0.1:5000/`.

## 🐳 Docker

Build:

```bash
docker build -t pneumonia-ai .
```

Run:

```bash
docker run -p 5000:5000 pneumonia-ai
```

Health check:

```text
GET /health
```

## 🔄 CI/CD

The included Jenkins pipeline demonstrates:

1. Source checkout
2. Docker image build
3. Container startup
4. Health/smoke test
5. Optional Docker Hub push
6. Cleanup

## ⚠️ Repository Safety

Before publishing this project, remove generated/private files such as:

- `instance/database.db`
- uploaded patient/X-ray images
- personal profile images
- model/cache files if not intended for distribution
- `.env` and credentials

Use Git LFS for large model files if you decide to keep the trained model in GitHub.

## 🔮 Future Improvements

- Add model performance metrics and confusion matrix
- Add explainable AI such as Grad-CAM
- Improve input validation and upload security
- Add role-based access control
- Add automated unit/integration tests
- Deploy to a cloud platform
- Add PDF report generation

## 👨‍💻 Project Type

Final-year / academic AI + web development project.
