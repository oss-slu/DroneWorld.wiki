This guide covers how to build, run, and manage Docker containers for Drone World.

# Step 1: Prerequisites
- [Docker](https://docs.docker.com/engine/install/)
- Docker Compose: Installed with Docker.

# Step 2: Setup
## Project Structure
Ensure your project structure looks like this (simplified):
```
backend/                # Python-based backend service
frontend/               # Node.js-based frontend service
config/
    settings.json       # Configuration file for AirSim
docker-compose.yml      # Docker Compose file to orchestrate the services
```

## Building and Running the Containers
To build and run both services (backend and frontend):  
```
docker compose up --build
```
- **Frontend:** http://localhost:3000
- **Backend:** http://localhost:5000

## Managing Containers
- **Stop all services:**
```
docker compose down
```
- **Check status:**
```
docker compose ps
```

## Updating Containers
After making changes to the code, rebuild and restart containers:
```
docker compose up --build
```