

# Dockerized Python Flask Application

This project demonstrates how to build and deploy a simple **Python Flask web application** using **Docker**. The application is containerized to ensure consistent deployment across environments.

---

##  Features

- Python Flask web application
- Dockerized using a custom Dockerfile
- Automated dependency installation
- Runs inside a Docker container
- Application exposed using Docker port mapping

---
 
##  Technologies Used

- Python 3
- Flask
- Docker

---

## 📁 Project Structure

├── app.py
├── requirements.txt
├── Dockerfile
└── README.md

---

## ⚙️ Prerequisites

Make sure you have the following installed:

- Docker  
- Python (optional, only if running without Docker)

---

##  Docker Setup & Run

### 🔹 Step 1: Build Docker Image
![alt text](image.png)

```bash
docker build -t flask-docker-app .
docker run -d -p 5000:5000 --name flask_app flask-docker-app

http://localhost:5000
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

![alt text](3-1.png)
![alt text](4-1.png)
![alt text](5.png)
Rutuja Patil
MCA Graduate | DevOps & Cloud Engineer

