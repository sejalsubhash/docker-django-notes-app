
# Notes App – AWS EC2 Deployment with Docker & Docker Compose

A full-stack **Django** + **MySQL** application served via **Gunicorn** and **Nginx**, containerized with **Docker** and deployed on **AWS EC2**.

---

## 📂 Project Structure
```

.
├── api/                # API related code
├── mynotes/            # Django app for notes
├── nginx/              # Nginx configuration and Dockerfile
│   ├── Dockerfile
│   └── default.conf
├── notesapp/           # Main Django project settings
├── staticfiles/        # Collected static files
├── .env                # Environment variables
├── Dockerfile          # Django app Dockerfile
├── docker-compose.yml  # Multi-container setup
├── manage.py           # Django management script
└── requirements.txt    # Python dependencies

````

---

## 🛠 Tech Stack
- **Backend:** Django, Django REST Framework
- **Database:** MySQL (via Docker)
- **Server:** Gunicorn + Nginx
- **Containerization:** Docker, Docker Compose, Docker Networks
- **Cloud Hosting:** AWS EC2

---

## ⚙️ Setup Instructions (Local Development)

### 1️⃣ Clone the repository
```bash
git clone <repo_url>
cd <repo_name>
````

### 2️⃣ Create `.env` file

```env
DB_NAME=test_db
DB_USER=root
DB_PASSWORD=root
DB_PORT=3306
DB_HOST=db
```

### 3️⃣ Build and run containers

```bash
docker-compose up --build
```

---

## ☁️ AWS EC2 Deployment Guide

### 1️⃣ Launch EC2 Instance

* Choose **Ubuntu 20.04 LTS** (or similar)
* Assign **Elastic IP** (optional but recommended)
* Allow inbound rules for ports:

  * `22` (SSH)
  * `80` (HTTP)
  * `443` (HTTPS)
  * `8000` (optional for direct Django access)

### 2️⃣ Connect to EC2

```bash
ssh -i your-key.pem ubuntu@your-ec2-public-ip
```

### 3️⃣ Install Docker & Docker Compose

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
sudo usermod -aG docker ubuntu
newgrp docker
```

### 4️⃣ Copy Project to EC2

On your local machine:

```bash
scp -i your-key.pem -r . ubuntu@your-ec2-public-ip:/home/ubuntu/
```

### 5️⃣ Create Docker Network 

```bash
docker network create notes-app
```

### 6️⃣ Start Services in Detached Mode

```bash
docker-compose up --build -d
```

---

## 🔗 Access the Application

* **Public URL:** `http://<your-ec2-public-ip>`
* If using a domain (e.g., `muktigreentourism.in`), update your DNS A record to point to the EC2 Elastic IP.

---

## 📜 Common Commands

```bash
# View logs
docker-compose logs -f

# Restart services
docker-compose restart

# Stop all containers
docker-compose down
```

---

## 🛡 Security Recommendations

* Change MySQL root password in `.env` before production.
* Restrict inbound security group rules to necessary IP ranges.
* Set `DEBUG=False` in Django settings for production.
* Use HTTPS with SSL certificates (e.g., via Let's Encrypt).
* Regularly back up the MySQL data volume.

---

