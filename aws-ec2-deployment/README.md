# 🚀 AWS EC2 Deployment Project

## 📌 Project Overview
This project demonstrates the deployment of an application on an AWS EC2 instance using Linux server configuration and Git workflow.

---

## 🔧 Steps Performed

- Launched AWS EC2 instance
- Configured Security Groups (Allowed SSH & HTTP)
- Connected to EC2 using SSH
- Updated server packages
- Installed Git and required dependencies
- Cloned project repository
- Deployed application
- Verified deployment in browser

---

## 💻 Commands Used

```bash
ssh -i key.pem ec2-user@public-ip
sudo yum update -y
sudo yum install git -y
git clone <repository-url>
cd project-folder
```

---

## 🛠 Tools & Technologies Used

- AWS EC2
- Amazon Linux
- Git & GitHub
- SSH
- Linux Command Line
---

## 🏗 Architecture

User → Browser → AWS EC2 (Amazon Linux) → Application

## 📷 Screenshot
![photo 1](https://github.com/user-attachments/assets/f03c9f3c-afb3-4ba6-94e3-5cfe0a1c90c4)
![photo 2](https://github.com/user-attachments/assets/5dd53837-e1f5-4700-84e8-c35c0a152316)
![photo3](https://github.com/user-attachments/assets/ff43a9eb-2971-483d-9d80-272c9db82fca)
![photo 4](https://github.com/user-attachments/assets/990a496f-f8a5-4c1d-807c-aeb310c5b20a)
![photo 5](https://github.com/user-attachments/assets/d327d63f-6bd1-4375-842a-951fe604511e)
![photo 6](https://github.com/user-attachments/assets/daa4f2b2-6c78-4726-913d-8a84e622e19a)
![photo 7](https://github.com/user-attachments/assets/26bb7fc7-f8c6-461c-8e09-6ce7b041bf35)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       ## 🎯 Learning Outcome

- Gained hands-on experience with AWS EC2
- Understood server setup and configuration
- Practiced real-world cloud deployment workflow
- Improved Linux command-line skills
