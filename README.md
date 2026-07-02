# 🚀 Static Website CI/CD Pipeline (Jenkins + GitHub + Nginx)

## 📌 Project Overview

This project demonstrates a **complete CI/CD pipeline** for deploying a static website using:

- GitHub (Source Code Management)
- Jenkins (CI/CD Automation)
- Git Webhook (Auto Trigger)
- Nginx (Web Server)
- Linux EC2 (Deployment Environment)

Whenever a developer pushes code to GitHub, Jenkins automatically pulls the latest changes and deploys them to an Nginx server.

---

## 🎯 Objectives

- Automate deployment of static website
- Understand CI/CD pipeline workflow
- Use Jenkins Freestyle Job
- Integrate GitHub Webhook with Jenkins
- Deploy website on Nginx server

---

## 🏗️ Architecture

```
Developer
   │
   │ Git Push
   ▼
GitHub Repository
   │
   │ Webhook Trigger
   ▼
Jenkins Server (Agent/Master)
   │
   │ Clone Latest Code
   ▼
Workspace (/home/ubuntu/workspace)
   │
   │ Copy Files
   ▼
Nginx Web Server (/var/www/html)
   │
   ▼
Website Live 🚀
```

---

## 🛠️ Tech Stack

- Git & GitHub
- Jenkins (Freestyle Project)
- Linux (Ubuntu EC2)
- Nginx Web Server
- Shell Scripting

---

## ⚙️ Setup Instructions

---

## 1️⃣ Install Jenkins

```bash
sudo apt update
sudo apt install jenkins -y
sudo systemctl start jenkins
```

Access:
```
http://<EC2-IP>:8080
```

---

## 2️⃣ Install Nginx

```bash
sudo apt update
sudo apt install nginx -y
```

Check:
```
http://<EC2-IP>
```

---

## 3️⃣ Install Git

```bash
sudo apt install git -y
```

---

## 4️⃣ Create Jenkins Freestyle Job

- New Item → Freestyle Project
- Name: `html_project`

---

## 5️⃣ Configure GitHub Repo

```
Source Code Management → Git
Repo URL: https://github.com/<your-repo>.git
```

---

## 6️⃣ Enable Webhook

GitHub → Settings → Webhooks

```
Payload URL:
http://<JENKINS-IP>:8080/github-webhook/

Content Type:
application/json
```

---

## 7️⃣ Build Step (Deployment)

```bash
cp -r * /var/www/html/
```

---

## ⚠️ Permission Fix (Important)

If deployment fails:

```bash
sudo chown -R ubuntu:ubuntu /var/www/html
```

Then retry build.

---

## 🔄 CI/CD Flow

1. Developer pushes code to GitHub  
2. GitHub triggers Jenkins via webhook  
3. Jenkins pulls latest code  
4. Jenkins copies files to Nginx directory  
5. Website gets updated automatically  

---

## 🚀 Key Learning

- Jenkins job automation
- GitHub webhook integration
- CI/CD pipeline basics
- Workspace concept in Jenkins
- Static website deployment
- Linux permissions handling

---

## ❗ Common Issue

### Permission Denied Error

```
cp: cannot create file /var/www/html: Permission denied
```

### Fix:

```bash
sudo chown -R ubuntu:ubuntu /var/www/html
```

---

## 🎯 Outcome

After completing this project, you will understand:

- Basic CI/CD pipeline flow
- Jenkins automation
- Webhook triggers
- Linux-based deployment
- Real-world DevOps workflow

---

## 👨‍💻 Author

Sahil Dhiman

---

## ⭐ If you like this project

Give a star ⭐ to the repository and keep building DevOps projects 🚀
