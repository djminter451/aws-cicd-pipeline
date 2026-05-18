# AWS CI/CD Pipeline with GitHub Actions and Amazon ECR

## Overview
This project demonstrates a production-style CI/CD pipeline that automatically builds and publishes a Docker image for a Python Flask web application to Amazon Elastic Container Registry (ECR) using GitHub Actions.

The pipeline is triggered whenever code is pushed to the main branch and securely authenticates to AWS using GitHub Secrets.

## Architecture
Git Push → GitHub Actions → Build Docker Image → Authenticate to AWS → Push Image to Amazon ECR

## Technologies Used
- Python
- Flask
- Docker
- GitHub Actions
- AWS IAM
- Amazon ECR
- GitHub Secrets

## Repository Structure
```text
.
├── .github/workflows/deploy.yml
├── app.py
├── dockerfile
├── requirements.txt
└── README.md
```

## CI/CD Workflow
1. Developer pushes code to GitHub.
2. GitHub Actions workflow starts automatically.
3. AWS credentials are loaded securely from GitHub Secrets.
4. Docker image is built from the application source.
5. Image is tagged for Amazon ECR.
6. Image is pushed to a private ECR repository.

## Skills Demonstrated
- CI/CD pipeline automation
- Docker image creation and tagging
- AWS ECR integration
- Secure credential management
- Git-based workflow automation
- Troubleshooting IAM authentication issues

## Resume Highlights
Designed and implemented an automated CI/CD pipeline using GitHub Actions, Docker, Python Flask, and AWS ECR to build and publish container images with secure IAM-based authentication.

## Future Enhancements
- Deploy container to Amazon ECS
- Provision infrastructure using Terraform
- Add automated unit testing
- Add security scanning
- Implement GitHub OIDC authentication
