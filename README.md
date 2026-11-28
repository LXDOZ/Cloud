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
docker run -d -p 8080:80 --name my-quasar-frontend-container my-quasar-frontend:latest
```

## Docker Compose

```bash
docker compose up -d --build
docker compose down
```