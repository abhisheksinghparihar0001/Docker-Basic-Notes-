# 🐳 Docker Basic Notes

A beginner-friendly collection of Docker notes with commonly used commands and concepts.

---

# 📌 What is Docker?

Docker is an open-source platform that allows developers to build, package, and run applications inside lightweight containers.

### Benefits of Docker

- Platform Independent
- Fast Deployment
- Easy Scaling
- Lightweight
- Consistent Development Environment

---

# 📦 Docker Architecture

- Docker Client
- Docker Daemon
- Docker Images
- Docker Containers
- Docker Registry (Docker Hub)

---

# 🔧 Installation Check

```bash
docker --version
docker info
```

---

# 📥 Pull an Image

```bash
docker pull nginx
```

```bash
docker pull ubuntu
```

---

# 📋 List Images

```bash
docker images
```

---

# 🚀 Run a Container

```bash
docker run nginx
```

Run in detached mode:

```bash
docker run -d nginx
```

Run with custom name:

```bash
docker run -d --name my-nginx nginx
```

Port Mapping:

```bash
docker run -d -p 8080:80 nginx
```

---

# 📄 List Containers

Running Containers:

```bash
docker ps
```

All Containers:

```bash
docker ps -a
```

---

# ⛔ Stop Container

```bash
docker stop container_name
```

---

# ▶️ Start Container

```bash
docker start container_name
```

---

# 🔄 Restart Container

```bash
docker restart container_name
```

---

# ❌ Remove Container

```bash
docker rm container_name
```

Force Remove:

```bash
docker rm -f container_name
```

---

# 🗑 Remove Image

```bash
docker rmi image_name
```

---

# 📜 Container Logs

```bash
docker logs container_name
```

Follow logs:

```bash
docker logs -f container_name
```

---

# 💻 Execute Commands Inside Container

```bash
docker exec -it container_name bash
```

or

```bash
docker exec -it container_name sh
```

---

# 📂 Copy Files

Host → Container

```bash
docker cp file.txt container_name:/app
```

Container → Host

```bash
docker cp container_name:/app/file.txt .
```

---

# 📦 Docker Volumes

Create Volume:

```bash
docker volume create my-volume
```

List Volumes:

```bash
docker volume ls
```

Use Volume:

```bash
docker run -d -v my-volume:/data nginx
```

---

# 🌐 Docker Network

List Networks:

```bash
docker network ls
```

Create Network:

```bash
docker network create my-network
```

Run Container on Network:

```bash
docker run -d --network=my-network nginx
```

---

# 🏗 Build Docker Image

```bash
docker build -t my-app .
```

---

# 🚢 Push Image to Docker Hub

Login:

```bash
docker login
```

Tag Image:

```bash
docker tag my-app username/my-app:v1
```

Push Image:

```bash
docker push username/my-app:v1
```

---

# 📄 Dockerfile Example

```dockerfile
FROM nginx:latest

COPY . /usr/share/nginx/html

EXPOSE 80
```

Build:

```bash
docker build -t my-nginx .
```

Run:

```bash
docker run -d -p 8080:80 my-nginx
```

---

# 📋 Docker Compose Example

```yaml
version: '3'

services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

Run:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

---

# 🧹 Cleanup Commands

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused volumes:

```bash
docker volume prune
```

Remove everything unused:

```bash
docker system prune -a
```

---

# 📚 Common Docker Commands

| Command | Description |
|----------|-------------|
| docker images | List images |
| docker ps | Running containers |
| docker ps -a | All containers |
| docker pull | Download image |
| docker run | Run container |
| docker stop | Stop container |
| docker start | Start container |
| docker restart | Restart container |
| docker rm | Remove container |
| docker rmi | Remove image |
| docker logs | View logs |
| docker exec | Access container |
| docker build | Build image |
| docker compose up | Start compose services |
| docker compose down | Stop compose services |

---

# 📖 Learning Resources

- Docker Basics
- Dockerfile
- Docker Compose
- Docker Networking
- Docker Volumes
- Docker Hub

---

## ⭐ If you found these notes useful, don't forget to Star the repository!
