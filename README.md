# 🚀 Automated Amazon EKS Deployment using Terraform and GitHub Actions

## Overview

This project demonstrates the automated deployment of an Amazon Elastic Kubernetes Service (EKS) cluster using Terraform and GitHub Actions.

The infrastructure is provisioned using Infrastructure as Code (IaC) principles, while GitHub Actions automates the deployment workflow. This project showcases modern DevOps practices for deploying scalable and secure Kubernetes infrastructure on AWS.

---

## Author

**Fardeen Mohammad**

📧 [fardeenmohammad749@gmail.com](mailto:fardeenmohammad749@gmail.com)

🔗 LinkedIn: https://linkedin.com/in/mohammadfardeen-profile

🔗 GitHub: https://github.com/fardeenmohammad749

---

## Technologies Used

* AWS EKS
* Terraform
* GitHub Actions
* Kubernetes
* Docker
* AWS IAM
* AWS VPC
* AWS EC2
* AWS CloudWatch
* Git & GitHub

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
├── eks/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── dev.tfvars
├── modules/
└── README.md
```

---

## Project Objectives

* Deploy an Amazon EKS cluster using Terraform
* Automate infrastructure provisioning
* Implement CI/CD using GitHub Actions
* Follow Infrastructure as Code (IaC) best practices
* Create a scalable Kubernetes environment

---

## Architecture

```text
GitHub Repository
        |
GitHub Actions
        |
Terraform
        |
AWS Infrastructure (VPC, IAM, Security Groups)
        |
Amazon EKS Cluster
        |
Kubernetes Applications
```

---

## Features

* Automated EKS Cluster Deployment
* Infrastructure as Code (Terraform)
* GitHub Actions CI/CD Pipeline
* AWS Networking Configuration
* Scalable Kubernetes Environment
* Reusable Terraform Modules

---

## Deployment Workflow

1. Push code to GitHub Repository
2. GitHub Actions workflow starts automatically
3. Terraform validates configuration
4. Terraform provisions AWS resources
5. Amazon EKS Cluster is created
6. Kubernetes workloads are deployed

---

## Skills Demonstrated

* AWS Cloud Infrastructure
* Terraform
* Kubernetes
* CI/CD Automation
* Infrastructure as Code
* GitHub Actions
* Cloud Security
* Cloud Monitoring
* Version Control

---

## Future Improvements

* Prometheus Monitoring
* Grafana Dashboards
* Terraform Remote State Management
* Security Scanning
* Blue-Green Deployment Strategy

---

## License

This project is maintained for learning, portfolio, and DevOps demonstration purposes.
