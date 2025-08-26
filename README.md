# Django Todo-List
## Introduction
This project is a todo-list application created using the Django framework for python. The todo-list supports multiple users, and allows new users to register with a username and password. Pages for each user are inaccessible without that user being signed in, so the to-do list data for each user is private.

The project uses a MySQL database with Django for the backend, then Django's template engine for the frontend:

## File Structure
```

├── todo_list
│   ├── settings.py
│   ├── urls.py  
│   └── *.py
│
├── todo_app
│   ├── migrations
│   ├──static
│   │   └── todo_app
│   │       └──style.css
│   ├── templates
│   │   └── todo_app
│   │       └── *.html
│   ├── models.py  
│   ├── urls.py  
│   ├── views.py  
│   └── *.py
│
├── accounts
│   ├── migrations
│   ├── templates
│   │   └── accounts
│   │       └── *.html
│   ├── models.py  
│   ├── urls.py  
│   ├── views.py  
│   └── *.py
│
├── manage.py
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

The file structure of a Django project is pretty bulky. Many files exist just from creating the project and creating apps though, and several were never modified. The main areas that were modified within the program were the **urls.py** files (some of which were created by me), the **views.py** files, and on occasion, the **models.py** files and **settings.py** file. The files I created were pretty much only front-end files like .html and .css files, along with the files for Docker.

## Instructions

# 📝 Django To-Do List App with Docker Deployment on AWS

This is a **Django-based To-Do List web application** deployed on an **AWS EC2 instance** using **Docker and Docker Compose**.  
It includes a **MySQL database** and a fully containerized setup for easy deployment and scaling.
---

## 📌 Table of Contents
1. [Project Overview](#project-overview)  
2. [Features](#features)  
3. [Tech Stack](#tech-stack)  
4. [Project Structure](#project-structure)  
5. [Prerequisites](#prerequisites)  
6. [Step-by-Step Deployment Guide](#step-by-step-deployment-guide)  
   - [1. Launch EC2 and Install Docker](#1-launch-ec2-and-install-docker)  
   - [2. Clone Repository](#2-clone-repository)  
   - [3. Build and Run Containers](#3-build-and-run-containers)  
   - [4. Database Migration](#4-database-migration)  
   - [5. Create Superuser](#5-create-superuser)  
   - [6. Access Application](#6-access-application)  
   - [7. Check Database](#7-check-database)  
7. [Useful Commands](#useful-commands)  
8. [Security Notes](#security-notes)  
9. [Future Enhancements](#future-enhancements)  

---

## 📖 Project Overview
The **To-Do List App** is a simple task management system where users can:
- Add tasks
- Edit tasks
- Mark tasks as complete
- Delete tasks

The application is built with **Django**, containerized with **Docker**, and uses **MySQL** as the database.  
Deployment is done on **AWS EC2** for hosting.

---

## ✨ Features
- CRUD operations for tasks  
- Admin panel to manage tasks and users  
- MySQL database integration  
- Dockerized for portability and easy deployment  
- Runs on AWS EC2 (Ubuntu)  

---

## 🛠 Tech Stack
- **Frontend:** Django Templates (HTML, CSS, Bootstrap)  
- **Backend:** Django (Python)  
- **Database:** MySQL 5.7  
- **Deployment:** Docker, Docker Compose, AWS EC2  
- **OS:** Ubuntu 22.04  

---
---

## ✅ Prerequisites
Before deployment, make sure you have:
- An **AWS EC2 Ubuntu Instance** (t2.micro is enough for testing)  
- **Docker & Docker Compose** installed  
- Security group with ports **8000 (app)** and **3306 (MySQL)** open  
- Git installed  

---

## 🚀 Step-by-Step Deployment Guide

### 1. Launch EC2 and Install Docker
```
# Update system
sudo apt update -y
sudo apt upgrade -y

# Install Docker
sudo apt install docker.io -y

# Install Docker Compose
sudo apt install docker-compose -y

# Enable and start Docker
sudo systemctl enable docker
sudo systemctl start docker
```
---

### 2. Clone Repository
```
git clone https://github.com/yourusername/Django-Todo-List-Docker.git
cd Django-Todo-List-Docker

```
### 3. Build and Run Containers

```
docker compose up -d --build
docker compose ps
```

---

### 4. Database Migration

```
docker compose exec web python manage.py migrate
```

---

### 5. Create Superuser

```
docker compose exec web python manage.py createsuperuser
```

---

### 6.  Access Application

```
http://<EC2-PUBLIC-IP>:8000
```
---

### 7. Check Database

```
docker compose exec db mysql -u root -p
```

---

### USeful Commands

```
# Start containers
docker compose up -d

# Stop containers
docker compose down

# Rebuild containers
docker compose up -d --build

# View logs
docker compose logs -f web
docker compose logs -f db
```
### Security Notes 

Make sure the EC2 security group is configured properly:

Go to EC2 Dashboard → Instances → Select Your Instance → Security → Security Groups

Edit inbound rules:

SSH (22) → Source: Your IP

HTTP (80) → Source: Anywhere (0.0.0.0/0, ::/0)

Custom TCP (8000) → Source: Anywhere (0.0.0.0/0, ::/0)

Save rules.

⚠️ Note: Allowing 0.0.0.0/0 for port 8000 is fine for testing, but for production:

Use Nginx reverse proxy on port 80/443 instead of exposing port 8000 directly.

Restrict SSH to only your IP.

