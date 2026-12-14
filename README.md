# My First Docker Website

A small static website built with HTML, CSS and JavaScript and served by Nginx in Docker.

## Run locally
Open `index.html` in a browser.

## Build and run with Docker
```bash
docker build -t my-first-website:v1 .
docker run -d --name my-first-website -p 8080:80 my-first-website:v1
```

Open http://localhost:8080

## Publish
Tag the image with your Docker Hub username and push it:
```bash
docker login
docker tag my-first-website:v1 YOUR_DOCKERHUB_USERNAME/my-first-website:v1
docker push YOUR_DOCKERHUB_USERNAME/my-first-website:v1
```
"# Docker-img" 
