# 🚀 AWS High Availability Scalable Infrastructure

> Design and Deploy a Highly Available and Scalable Web Infrastructure on AWS using core AWS services.

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)
![EC2](https://img.shields.io/badge/EC2-Compute-yellow?style=for-the-badge)
![VPC](https://img.shields.io/badge/VPC-Network-blue?style=for-the-badge)
![S3](https://img.shields.io/badge/S3-Storage-green?style=for-the-badge)
![Auto Scaling](https://img.shields.io/badge/AutoScaling-Enabled-success?style=for-the-badge)

---

# 📌 Project Overview

This project demonstrates how to design and deploy a **Highly Available**, **Scalable**, and **Fault-Tolerant** web infrastructure on **Amazon Web Services (AWS)**.

The infrastructure ensures:

- High Availability
- Load Balancing
- Automatic Scaling
- Monitoring
- Email Notifications
- Secure Networking
- Scalable Architecture

---

# 🎯 Objective

The goal of this project is to deploy a web application on AWS that automatically handles traffic spikes while maintaining high availability and minimizing downtime.

---

# 🏗️ AWS Services Used

- Amazon VPC
- EC2 Instances
- Application Load Balancer (ALB)
- Auto Scaling Group
- Amazon CloudWatch
- Amazon SNS
- Amazon S3
- NAT Gateway
- Internet Gateway
- Route Tables
- Security Groups
- IAM Roles (Optional)

---

# 🖥️ Architecture

```
                    Internet
                        │
                        ▼
              Internet Gateway
                        │
                        ▼
             Public Subnet (Bastion Host)
                        │
                Application Load Balancer
                 /                    \
                /                      \
     Private EC2 Server 1      Private EC2 Server 2
                │                      │
                └──── Auto Scaling Group ────┐
                                             │
                                      CloudWatch
                                             │
                                             ▼
                                           SNS
                                             │
                                       Email Alerts

                    S3 Bucket
          (Static Website Resources)

```

---

# 📂 Project Workflow

## 1. Create Custom VPC

- Custom VPC
- CIDR Block: `10.0.0.0/16`

---

## 2. Create Subnets

- Public Subnet
- Private Subnet 1
- Private Subnet 2

Each private subnet is placed in a different Availability Zone for High Availability.

---

## 3. Configure Networking

- Internet Gateway
- NAT Gateway
- Public Route Table
- Private Route Tables

---

## 4. Launch EC2 Instances

### Public Instance

- Ubuntu Server
- Bastion Host

### Private Instances

- Ubuntu
- Apache2 Installed
- Web Application Hosted

---

## 5. Install Apache Web Server

```bash
sudo apt update
sudo apt install apache2
sudo systemctl start apache2
sudo systemctl enable apache2
```

---

## 6. Deploy Website

Website files were deployed inside

```
/var/www/html
```

using:

- SCP
- Nano
- Git Clone

---

## 7. Configure Application Load Balancer

Features

- Internet Facing
- HTTP Listener
- Health Checks
- Target Group
- Traffic Distribution

---

## 8. Configure Auto Scaling

Launch Template

Auto Scaling Group

Minimum Capacity

```
2
```

Desired Capacity

```
2
```

Maximum Capacity

```
4
```

Scaling Policy

```
CPU > 65%
```

Automatically launches new EC2 instances.

---

## 9. Configure CloudWatch

CloudWatch continuously monitors:

- CPU Utilization
- EC2 Health
- Scaling Events

Threshold

```
65%
```

---

## 10. Configure SNS Notifications

Whenever

- CPU exceeds threshold
- Scaling starts
- Scaling ends

An email notification is sent automatically.

---

## 11. Store Website Content in Amazon S3

Bucket stores

- HTML Files
- Images
- Static Content

---

# 📊 Testing

Stress test was performed using

```bash
sudo apt install stress

stress --cpu 2 --timeout 300
```

Results

- CPU crossed 65%
- CloudWatch Alarm Triggered
- SNS Email Received
- Auto Scaling Launched New EC2 Instance

---

# 🔒 Security Features

- Private EC2 Instances
- Security Groups
- NAT Gateway
- IAM Roles
- No Public Access to Private Servers

---

# 📈 High Availability Features

✔ Multiple Availability Zones

✔ Application Load Balancer

✔ Health Checks

✔ Auto Scaling

✔ CloudWatch Monitoring

✔ SNS Notifications

---

# 📁 Project Structure

```
AWS-High-Availability-Infrastructure
│
├── README.md
├── screenshots/
│   ├── vpc.png
│   ├── subnet.png
│   ├── igw.png
│   ├── ec2.png
│   ├── alb.png
│   ├── autoscaling.png
│   ├── cloudwatch.png
│   ├── sns.png
│   ├── s3.png
│   └── architecture.png
│
└── website/
    ├── index.html
    ├── style.css
    └── images/
```

---

# 🚀 Future Improvements

- Infrastructure as Code (Terraform)
- AWS CLI Automation
- CloudFormation
- CI/CD Pipeline
- Route53 Domain
- HTTPS using ACM
- AWS WAF
- Docker & Kubernetes Deployment

---

# 📌 Key Achievements

- Designed Highly Available Infrastructure
- Implemented Load Balancer
- Configured Auto Scaling
- Configured CloudWatch Monitoring
- Integrated SNS Notifications
- Hosted Website on EC2
- Used Amazon S3 for Storage
- Built Secure Network Architecture

---

# 👨‍💻 Author

**Nitin Singh Rawat**

B.Tech Computer Science Engineering

AWS Cloud Project

---

# ⭐ If you found this project useful, don't forget to Star the repository!
