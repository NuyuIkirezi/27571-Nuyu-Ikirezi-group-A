#  LAB 3 Docker and Docker Compose

<img width="1030" height="171" alt="7" src="https://github.com/user-attachments/assets/ea0f025f-a55d-4000-a9d1-58af51529b94" />
<img width="1393" height="160" alt="8" src="https://github.com/user-attachments/assets/18acc2de-6a2a-473d-8258-27fb90fd3591" />
<img width="1600" height="285" alt="9" src="https://github.com/user-attachments/assets/0e9e8d33-0adc-4e0d-9b67-4e138fdc001f" />
<img width="1600" height="556" alt="10" src="https://github.com/user-attachments/assets/6d352303-c136-44b6-ba43-ad6724b59e14" />

---

## Overview
This lab demonstrates containerization and orchestration using Docker and Docker Compose. The project showcases how to build, deploy, and manage multi-container applications efficiently.

## Objectives
- Understand Docker fundamentals and containerization
- Create Dockerfiles for application containerization
- Use Docker Compose for multi-container orchestration
- Implement best practices for container networking and volume management
- Deploy and manage containerized applications

## Prerequisites
- Docker (version 20.10+)
- Docker Compose (version 1.29+)
- Basic knowledge of command line
- Familiarity with containerization concepts

## Installation

### Install Docker
Follow the official Docker installation guide for your operating system:
- [Docker Desktop (Windows/Mac)](https://www.docker.com/products/docker-desktop)
- [Docker Engine (Linux)](https://docs.docker.com/engine/install/)

### Install Docker Compose
Docker Compose comes pre-installed with Docker Desktop. For standalone installation on Linux:
```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

## Project Structure
```
.
├── README.md
├── Dockerfile
├── docker-compose.yml
├── app/
│   ├── src/
│   └── requirements.txt (or package.json)
└── nginx/
    └── nginx.conf
```

## Key Concepts

### Docker
- **Image**: A lightweight, standalone executable package that includes everything needed to run an application
- **Container**: A running instance of an image
- **Dockerfile**: A text file containing instructions to build a Docker image

### Docker Compose
- **Service**: A container definition with configuration
- **Network**: Communication layer between containers
- **Volume**: Persistent data storage for containers

## Getting Started

### 1. Build Docker Images
```bash
# Build a specific service
docker build -t my-app:1.0 .

# Build all services with Docker Compose
docker-compose build
```

### 2. Run Containers
```bash
# Using Docker Compose (recommended)
docker-compose up -d

# View running containers
docker-compose ps

# View logs
docker-compose logs -f [service-name]
```

### 3. Stop and Remove Containers
```bash
# Stop containers
docker-compose down

# Remove volumes
docker-compose down -v
```

## Configuration Files

### Dockerfile Example
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### docker-compose.yml Example
```yaml
version: '3.8'

services:
  web:
    build: .
    container_name: my-app
    ports:
      - "5000:5000"
    volumes:
      - ./app:/app
    environment:
      - FLASK_ENV=development
    networks:
      - app-network

  db:
    image: postgres:13
    container_name: my-db
    environment:
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  db_data:

networks:
  app-network:
    driver: bridge
```

## Common Commands

| Command | Description |
|---------|-------------|
| `docker-compose up` | Start all services |
| `docker-compose down` | Stop and remove containers |
| `docker-compose logs` | View container logs |
| `docker-compose ps` | List running containers |
| `docker-compose exec [service] [command]` | Execute command in container |
| `docker-compose build` | Build service images |
| `docker ps` | List all running containers |
| `docker images` | List all Docker images |

## Networking

Containers in Docker Compose communicate through a dedicated network. Services can access each other using their service names as hostnames:

```python
# Example: Connect to database from app
import psycopg2
conn = psycopg2.connect(
    host="db",  # Service name from docker-compose.yml
    database="myapp",
    user="postgres",
    password="password"
)
```

## Volumes and Data Persistence

- **Bind Mounts**: Map host directories to container paths
- **Named Volumes**: Managed by Docker for persistent data
- **tmpfs**: In-memory storage (temporary)

## Best Practices

1. **Use multi-stage builds** to reduce image size
2. **Minimize layers** by combining RUN commands
3. **Use .dockerignore** to exclude unnecessary files
4. **Tag images properly** (use semantic versioning)
5. **Define resource limits** in docker-compose.yml
6. **Use environment variables** for configuration
7. **Health checks** for production deployments
8. **Keep containers lightweight** and single-purpose

## Troubleshooting

### Container won't start
```bash
docker-compose logs [service-name]
```

### Port conflicts
Change the port mapping in docker-compose.yml:
```yaml
ports:
  - "8000:5000"  # Host:Container
```

### Permission denied errors
```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Rebuild without cache
```bash
docker-compose build --no-cache
```

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Best Practices for Writing Dockerfiles](https://docs.docker.com/develop/dockerfile_best-practices/)
- [Docker Hub](https://hub.docker.com/)

## Lab Deliverables

- ✅ Functional Dockerfile
- ✅ Docker Compose configuration
- ✅ Multi-container application running
- ✅ Proper volume and network setup
- ✅ Documentation and usage instructions

## Group Information

**Repository**: NuyuIkirezi/27571-Nuyu-Ikirezi-group-A  
**Lab**: 3  
**Topic**: Docker and Docker Compose

## License

This project is part of an educational lab assignment.

---

**Last Updated**: June 2026  
**Status**: Complete
