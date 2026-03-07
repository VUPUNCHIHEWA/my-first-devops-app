# Simple Automated Deployment with Jenkins and Docker

This project demonstrates a basic DevOps pipeline to automate the deployment of a simple web application using **Jenkins** and **Docker**. It focuses on containerization and continuous integration principles.

## Project Overview
The goal of this project was to learn how to connect Jenkins and Docker on a Windows environment to automate the build-and-run process of a containerized application.

### Tech Stack
* **Web Server:** Nginx (Alpine)
* **Automation:** Jenkins
* **Containerization:** Docker
* **Environment:** Windows with TCP Bridge (Port 2375)

## How it Works

### 1. Containerization with Docker
I created a `Dockerfile` to package a simple HTML page into an Nginx web server. This ensures the app runs the same way regardless of the environment.

### 2. Automation with Jenkins
I configured a Jenkins pipeline that monitors the code. Every time a change is made:
* Jenkins triggers a build.
* It builds a new Docker image labeled `vishwani01/my-first-app`.
* It deploys the container to be accessed via a local port.

### 3. The Connection (TCP Bridge)
Since Jenkins and Docker run separately on Windows, I enabled the **Docker TCP socket (2375)** to allow Jenkins to send commands to the Docker daemon.

## Key Accomplishments
* **Successful Build:** Jenkins console output shows `Finished: SUCCESS` for the pipeline build.
* **Active Containers:** Successfully running both Jenkins and the web application as Docker containers.
* **Live Deployment:** The application is accessible on `localhost:8085`.

## How to Run Locally
1. Clone the repository.
2. Ensure Docker Desktop is running and "Expose daemon on tcp://localhost:2375" is enabled.
3. Set up a Jenkins job pointing to this repository.
4. Build the project and access it at `http://localhost:8085`.
