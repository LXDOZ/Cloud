# My Quasar + Express App

โปรเจกต์ Full-stack สำหรับ Lab 1.1–1.2 ประกอบด้วย Quasar SPA, Express API และ Docker Compose

## Development ในเครื่อง

```bash
npm --prefix backend install
npm --prefix backend start
```

เปิดอีก terminal ที่รากโปรเจกต์เพื่อรัน Quasar; dev server จะ proxy `/api` ไปยัง Express ที่ `localhost:3000`

```bash
npm --prefix frontend run dev
```

ถ้าต้องการกำหนดค่า backend ผ่าน environment file ให้คัดลอก `backend/.env.example` เป็น `backend/.env` (ไฟล์ `.env` จะไม่ถูก commit)

ตรวจ API โดยตรง:

```bash
curl http://localhost:3000/api/health
curl http://localhost:3000/api/demo
```

## Docker Compose

```bash
docker compose config
docker compose up -d --build
docker compose ps
curl http://localhost:8080/api/health
curl http://localhost:8080/api/demo
docker compose exec backend cat /app/logs/access.log
docker compose down
docker compose up -d
docker compose exec backend cat /app/logs/access.log
docker compose down
```

เปิดหน้าเว็บที่ http://localhost:8080/ ส่วน Nginx จะ proxy `/api/` ไปยัง Express บน Docker network และ named volume `backend-logs` เก็บ access log ต่อหลัง `docker compose down` (อย่าใช้ `docker compose down -v` หากต้องการเก็บ log ไว้)
