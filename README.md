# Automated CI/CD Pipeline for Apache Tomcat Deployment

## Project Overview

An end-to-end automated CI/CD pipeline for building, containerizing and deploying a Maven-based web application on AWS EC2 using Jenkins, Docker, Docker Hub and Apache Tomcat.

The pipeline automatically detects changes in the GitHub repository, builds the application, creates a versioned Docker image, pushes it to Docker Hub and deploys the updated application.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Server environment |
| Git & GitHub | Version control |
| Maven | Application build and WAR packaging |
| Jenkins | CI/CD automation |
| Docker | Containerization |
| Docker Hub | Container image registry |
| Apache Tomcat | Application deployment |

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Git Push| B[GitHub]
    B -->|Poll SCM| C[Jenkins]
    C --> D[Maven Build]
    D --> E[WAR File]
    E --> F[Docker Build]
    F --> G[Docker Hub]
    G --> H[Docker Container]
    H --> I[Apache Tomcat]
    I --> J[Web Application]
```

## CI/CD Pipeline Workflow

1. Developer pushes code changes to GitHub.
2. Jenkins detects changes using Poll SCM.
3. Jenkins retrieves the latest source code.
4. Maven builds and packages the application into a WAR file.
5. Docker builds an application image.
6. The Docker image is tagged using the Jenkins build number.
7. Jenkins authenticates with Docker Hub using stored credentials.
8. The image is pushed to Docker Hub.
9. The updated application is deployed inside a Docker container.
10. The deployment is verified through the browser.

## AWS Infrastructure

- Instance type: t3.micro
- Operating system: Ubuntu Linux
- Region: Mumbai (ap-south-1)
- EBS storage: 20 GiB
- Swap memory: 2 GiB
- Jenkins port: 8080
- Application port: 8081
- Jenkins access secured through SSH tunnelling.

## Troubleshooting and Solutions

| Issue | Solution |
|---|---|
| Jenkins configuration corruption | Restored the configuration from backup |
| Jenkins login failure | Recovered user authentication |
| Insufficient disk space | Expanded EBS storage from 8 GiB to 20 GiB |
| Low available memory | Configured 2 GiB swap space |
| Jenkins executor offline | Configured a disk-backed temporary directory |
| Docker Hub authentication failure | Corrected Jenkins credentials |
| Tomcat HTTP 404 error | Identified and used the correct application context path |
| SSH connection interruptions | Re-established SSH connections and tunnelling |

## Security Practices

- Stored Docker Hub credentials securely in Jenkins.
- Used SSH key-based authentication.
- Restricted Jenkins access to localhost.
- Accessed Jenkins through SSH port forwarding.
- Avoided storing credentials directly in source code.

## Project Results

- Successfully implemented automated CI/CD deployment.
- Verified automatic build triggering through SCM changes.
- Successfully published versioned Docker images.
- Verified updated application deployment through the browser.
- Resolved infrastructure and deployment failures.

## Docker Hub Repository

https://hub.docker.com/r/aishhshetty/cicd-webapp

## Project Screenshots

Project implementation screenshots will be added here.

## Key Learnings

- CI/CD pipeline implementation
- AWS infrastructure management
- Linux administration
- Docker image versioning
- Jenkins credential management
- Automated application deployment
- Infrastructure troubleshooting

## Project Status

Successfully implemented and tested.

The AWS EC2 instance was terminated after successful verification to avoid unnecessary cloud costs. Source code and Docker images remain available.

## Author

**Aishwarya S Shetty**

Aspiring DevOps Engineer

GitHub: https://github.com/aishhshetty07
