# Dockerized Node.js Sample Project

This repository contains a simple Node.js + Express application created to learn and test Dockerization with a minimal setup.

The purpose of this project is to:
- Understand basic Docker concepts
- Dockerize a simple Node.js application
- Run the same application locally and on a server (e.g. DigitalOcean droplet)
- Practice moving from manual/PM2-based deployment to Docker-based deployment

This is a learning/sample project and is not intended for production use.

## Tech Stack

- Node.js
- Express
- Docker
- Docker Desktop (for local development)


## Running the Application Without Docker

Install dependencies:

```bash
npm install
```

Start the application:
```bash
npm start
```

The application will be available at:
http://localhost:3000

## Running the Application With Docker

Prerequisites
Make sure Docker is installed and running on your machine.

Verify Docker installation:
```bash
docker --version
docker info
```

### Build the Docker Image

From the root directory of the project:
```bash
docker build -t docker-node-sample .
```
This command builds a Docker image using the Dockerfile in this repository.

Run the Docker Container
```bash
docker run -p 3000:3000 docker-node-sample
```

Open the browser and navigate to:
http://localhost:3000


