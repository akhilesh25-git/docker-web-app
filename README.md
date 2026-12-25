# Dockerized Static Web Application

A simple static website built using HTML and CSS, containerized using Docker and served through Nginx.

## Features
- Static webpage built with HTML and CSS.
- Nginx web server using Alpine Linux.
- Docker image creation using a custom Dockerfile.
- Containerized application accessible through a local port.

## Technologies Used
- HTML
- CSS
- Docker
- Nginx
- Git and GitHub

## Project Structure

```text
docker-web-app/
├── index.html
├── style.css
├── Dockerfile
└── README.md
```

## How to Run

### 1. Build the Docker image

```bash
docker build -t docker-web-app .
```

### 2. Run the container

```bash
docker run -d -p 8080:80 --name my-web-container docker-web-app
```

### 3. Access the application

Open the following URL in your browser:

```text
http://localhost:8080
```

### 4. Stop the container

```bash
docker stop my-web-container
```

### 5. Remove the container

```bash
docker rm my-web-container
```

## Learning Outcomes
- Understanding Docker images and containers.
- Writing a Dockerfile.
- Building and running Docker containers.
- Serving a static website using Nginx.
- Managing project versions using Git and GitHub.

---

**Status:** Successfully deployed locally using Docker.