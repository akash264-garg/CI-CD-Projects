
---

# Jenkins Declarative Pipeline for CI/CD with Docker

## Project Overview

This project demonstrates how to set up a **Jenkins Declarative Pipeline** for automating the Continuous Integration (CI) and Continuous Deployment (CD) of a simple Node.js web application. The pipeline includes building a Docker image, pushing it to Docker Hub, and deploying it to a target machine within the same subnet.

## Features

- A **Node.js** web application that serves a basic message.
- **Dockerfile** to containerize the web application.
- Jenkins **CI job** to build the Docker image and push it to **Docker Hub**.
- Jenkins **CD job** to deploy the Docker container on a target machine via SSH.

- ## Project Structure

```
.
├── app.js              # Node.js application file
├── package.json        # Node.js dependencies
├── Dockerfile          # Dockerfile to containerize the Node.js application
└── Jenkinsfile         # Jenkins pipeline definition for CI job

## Step-by-Step:

### 1. **Node.js Web Application**

The application is a simple Node.js server that listens on port 3000 and returns a message.

### 2. **Containerizing the Application**

The **Dockerfile** is used to containerize the Node.js application. It defines how to set up the container environment, copy the source code, install dependencies, and expose the necessary port.

### 3. **CI Pipeline (Build and Push Docker Image)**

A Jenkins **CI job** will:
- Checkout the source code from the GitHub repository.
- Build the Docker image using the Dockerfile.
- Push the Docker image to Docker Hub.

### 4. **CD Pipeline (Deploy to Target Machine)**

The **CD job** will:
- SSH into the target machine.
- Pull the latest Docker image from Docker Hub.
- Stop and remove any existing container.
- Run the new Docker container on the target machine.
