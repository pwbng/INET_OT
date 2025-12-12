# INET_OT Project Setup Guide

คู่มือการรันโปรเจคฉบับย่อ

## Prerequisites (สิ่งที่ต้องมี)
- [Node.js](https://nodejs.org/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Configuration (ค่า Config เบื้องต้น)
| Service | Port | Local URL |
|---------|------|-----------|
| Frontend | 3000 | `http://localhost:3000` |
| Backend | 5500 | `http://localhost:5500` |
| MySQL | 13306 | `localhost:13306` |
| phpMyAdmin | 8080 | `http://localhost:8080` |

**Database Credentials:**
- User: `root`
- Password: `rootpassword`
- Database: `tockOT`

---

## Installation & Run Steps

### 1. Database (MySQL)
รัน Database ด้วย Docker
```bash
cd MySQL
docker-compose up -d
```

### 2. Backend (Express)
เปิด Terminal ใหม่
```bash
cd Backend
npm install  # รันเฉพาะครั้งแรก
npm run dev
```

### 3. Frontend (Nuxt.js)
เปิด Terminal ใหม่
```bash
cd Frontend
npm install  # รันเฉพาะครั้งแรก
npm run dev
```

---

