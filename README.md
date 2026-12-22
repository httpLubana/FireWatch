

https://github.com/user-attachments/assets/5247fd68-8a18-4f52-acf5-3626df8048dc





# 🔥 FireWatch – AI-Powered Fire & Smoke Detection

FireWatch is a computer vision application designed to detect fire and smoke using deep learning and YOLO object detection models.

Developed as a Computer Engineering graduation project, FireWatch combines artificial intelligence, backend development, database management, and an interactive web interface.

## Features

- Fire and smoke detection from images
- Video-based detection
- Live camera detection
- Bounding boxes and confidence scores
- Telegram alert integration
- Detection history and statistics
- User registration and authentication
- Interactive dashboard

## Screenshots

### Image Detection

Fire and smoke detection on uploaded images.

![Image Detection](screenshots/image-detection.webp)

### Live Camera Detection

Real-time fire and smoke detection using a camera feed.

![Live Detection](screenshots/live-detection.png)

## Demo Video

Watch FireWatch in action, demonstrating AI-powered fire and smoke detection.





## Technologies

| Technology | Purpose |
|---|---|
| Python | Programming language |
| YOLO | Object detection |
| PyTorch | Deep learning |
| OpenCV | Image and video processing |
| FastAPI | Backend REST API |
| Streamlit | Web interface |
| SQLite | Database |
| SQLAlchemy | Database management |

## Project Structure

```text
FireWatch/
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   └── crud.py
├── frontend/
│   ├── app.py
│   └── weights/
│       └── newbest.pt
├── screenshots/
│   ├── image-detection.webp
│   ├── live-detection.png
│   └── demo.mp4
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation

Python 3.11 is recommended.

Clone the repository:

```bash
git clone https://github.com/httpLubana/FireWatch.git
cd FireWatch
```

Create a virtual environment and install dependencies:

```cmd
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Running the Application

### 1. Start the Backend

```cmd
cd backend
..\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

### 2. Start the Frontend

Open a second terminal in the project root:

```cmd
cd frontend
..\.venv\Scripts\python.exe -m streamlit run app.py
```

### 3. Open the Application

- Frontend: http://localhost:8501
- API documentation: http://localhost:8000/docs

## Telegram Alerts

Configure your own Telegram bot token and chat ID locally to enable notifications. Never publish real credentials.

## Disclaimer

This project is intended for educational and research purposes. It is not a replacement for certified fire detection and safety systems.

## Author

Developed as a Computer Engineering graduation project.

GitHub: https://github.com/httpLubana
