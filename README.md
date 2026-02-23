# Analog Clock on AWS EC2

A simple **Analog Clock Web Application** deployed on an **AWS EC2 instance** using **Apache (httpd)**.

This project demonstrates fundamental cloud and server deployment skills including EC2 provisioning, security group configuration, Apache setup, and secure file transfer using SCP.

---

## 📌 Project Description

The application is a lightweight static web app that displays a real-time analog clock built with **HTML, CSS, and JavaScript**.

The app is hosted on an **Amazon EC2 instance running Amazon Linux 2023**, configured with the **Apache web server**.

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript  
- **Cloud Platform:** AWS EC2  
- **Operating System:** Amazon Linux 2023  
- **Web Server:** Apache (httpd)

---

## 🏗️ Architecture

Browser → EC2 Instance → Apache Web Server → Analog Clock App

---

## 📸 Screenshots

### EC2 Instance Launch
![EC2 Launch](docs/launch-success.png)

### Instance Details
![Instance Summary](docs/instance-summary.png)

### Security Group Configuration
![Security Group](docs/security-group.png)

### Application Running on EC2
![Analog Clock](docs/analog-clock.png)

---

## 💻 Amazon Linux 2023 EC2 Setup via PowerShell

The EC2 instance was accessed remotely using **PowerShell SSH** for server configuration and Apache installation.

![Amazon Linux Setup](docs/Amazon-Linux-2023-EC2-Setup-via-PowerShell.png)

Key setup actions:

- Connected to EC2 via SSH  
- Updated system packages  
- Installed Apache (httpd)  
- Started and enabled Apache service  

---

## 📤 Uploading Website Files to EC2 via SCP

Project files were securely transferred from the local machine to the EC2 instance using **SCP in PowerShell**.

![SCP Upload](docs/Uploading-Website-Files-to-EC2-via-SCP.png)

Example command used:

```powershell
scp -i "C:\path\to\key.pem" index.html ec2-user@<public-ip>:~/
```
After uploading, the file was moved to Apache’s web root:
```
sudo mv ~/index.html /var/www/html/
```
## 🚀 What I Implemented

- Launched and configured an AWS EC2 instance  
- Configured Security Group rules (SSH & HTTP)  
- Connected to the EC2 instance using PowerShell (SSH)  
- Installed and configured Apache (httpd) web server  
- Uploaded website files securely using SCP  
- Hosted and verified the static web application  

---

## 🎯 Key Learning Outcomes

- EC2 provisioning and management  
- Linux server configuration  
- Apache installation and service management  
- Secure remote access using SSH  
- Secure file transfer using SCP  
- Static website hosting on AWS  

---

## 👨‍💻 Author

**Soloman Antony**  
Cloud & DevOps Enthusiast

