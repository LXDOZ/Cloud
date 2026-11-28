# My Quasar + Express App

โครงสร้างนี้ประกอบด้วย Quasar frontend และ Express backend สำหรับใช้งานในบทเรียน

## Development

```bash
npm --prefix frontend install
npm --prefix frontend run dev
```

## Docker

```bash
docker build -t my-quasar-frontend:latest -f frontend/Dockerfile ./frontend
docker image ls my-quasar-frontend
docker run -d -p 8080:80 --name my-quasar-frontend-container my-quasar-frontend:latest
docker ps --filter name=my-quasar-frontend-container
curl -I http://localhost:8080/
docker stop my-quasar-frontend-container
docker rm my-quasar-frontend-container
```

## Docker Compose

```bash
docker compose config
docker compose up -d --build
docker compose ps
curl -I http://localhost:8080/
docker compose down
```
