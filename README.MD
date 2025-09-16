# Kong API Gateway with Docker Compose

This project demonstrates how to run **Kong API Gateway** using Docker Compose and configure simple routes that forward requests to backend services exposed on:

- `http://localhost:8000/test`
- `https://localhost:8444/test`
- `http://localhost:8000/whoami`
- `https://localhost:8444/whoami`

---

## 🚀 Prerequisites
- Docker
- Docker Compose

---

## 📦 Setup

1. Clone this repository (or copy the `docker-compose.yml` into a working directory).
2. Start Kong with:
   ```bash
   docker-compose up -d

## 🛑 Stop 

   ```bash
   docker-compose down
