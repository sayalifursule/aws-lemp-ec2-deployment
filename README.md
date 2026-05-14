# LEMP Stack Deployment on AWS EC2 (Nginx + PHP-FPM)

## Project Overview
This project demonstrates the deployment of a fully working **LEMP stack (Linux + Nginx + MySQL + PHP)** on an AWS EC2 instance.

The goal of this project is to understand real-world **cloud deployment, server configuration, and backend execution using PHP on a Linux-based environment**.

---

## Objective
To deploy a fully functional web server on AWS using LEMP stack and understand how web applications are hosted and served in production environments.

---

## Tech Stack
- AWS EC2 (Ubuntu)
- Nginx Web Server
- PHP 8.5-FPM
- Linux (Ubuntu)
- Git & GitHub

---

## Architecture
User Browser → AWS EC2 → Nginx → PHP-FPM → Response Output

---

## Live Project
👉 http://43.205.192.18/

---

## Screenshots

### EC2 Instance Running
<img width="1920" height="1020" alt="ec2" src="https://github.com/user-attachments/assets/f1636cd6-542a-49ab-b2b4-3af12b0f037b" />

---

### Security Group Configuration (Port 80 & 22 Open)
<img width="1920" height="1020" alt="security-group" src="https://github.com/user-attachments/assets/d7222cf3-7c72-445e-9850-b96a9e76614c" />

---

### Nginx Service Running Status
<img width="1920" height="1020" alt="nginx-status" src="https://github.com/user-attachments/assets/a3f6a1db-b420-4f94-afd8-159b17a87179" />

---

### PHP Working Test Page
<img width="1920" height="1020" alt="php-working" src="https://github.com/user-attachments/assets/9300448f-8aa9-4fb8-9b4c-4bf1546f453b" />

---

### Custom Frontend (index.html)
<img width="1920" height="1020" alt="frontend" src="https://github.com/user-attachments/assets/0664e21c-5f28-499b-9211-afcd61b4f773" />

---

## Setup Steps (High-Level)
- Launched AWS EC2 instance (Ubuntu)
- Installed Nginx web server
- Installed PHP 8.5-FPM
- Configured Nginx to process PHP files
- Deployed frontend (HTML/CSS)
- Created PHP test file to verify backend execution

---

## How It Works
1. User enters EC2 public IP in browser  
2. Request goes to Nginx web server  
3. If PHP request → forwarded to PHP-FPM  
4. PHP processes request  
5. Response is returned to browser  

---

## Key Learnings
- AWS EC2 instance setup and management
- Linux server administration
- Nginx configuration and reverse proxy concept
- PHP-FPM integration with web server
- Cloud deployment workflow
- Real-world debugging of server issues

---

## Challenges Faced
- Nginx PHP misconfiguration causing file download issue
- PHP-FPM socket mismatch
- Security group configuration errors
- Debugging connection refused errors on EC2

---

## Outcome
Successfully deployed a working cloud-based web server accessible publicly using AWS EC2 with full PHP backend support.

