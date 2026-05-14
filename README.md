# 🚀 Joshna Mary P — Resume Portfolio

A full-stack portfolio website powered by a **Spring Boot REST API** (backend) and a **React + Vite** app (frontend).  
All resume data lives in the backend; the frontend contains **zero hardcoded content**.

```
resume-project/
├── backend/                   # Spring Boot (Java 17) REST API
│   ├── pom.xml
│   └── src/main/java/com/joshna/resume/
│       ├── ResumeApplication.java
│       ├── controller/
│       │   ├── ResumeController.java
│       │   └── CorsConfig.java
│       ├── model/
│       │   └── Resume.java
│       └── service/
│           └── ResumeService.java
├── frontend/                  # React + Vite SPA
│   ├── package.json
│   ├── vite.config.js
│   ├── .env                   # VITE_API_URL for development
│   ├── index.html
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       ├── hooks/
│       │   └── useResume.js
│       └── components/
│           ├── Navbar.*
│           ├── Hero.*
│           ├── About.*
│           ├── Skills.*
│           ├── Experience.*
│           ├── Projects.*
│           ├── Contact.*
│           └── Footer.*
└── README.md
```

---

## API Endpoint

| Method | URL            | Response                  |
|--------|----------------|---------------------------|
| GET    | `/api/resume`  | Full resume JSON           |
| GET    | `/api/health`  | `"Resume API is running ✓"` |

---

## Quick Start (Local Development)

### 1. Backend

```bash
cd backend
./mvnw clean package -DskipTests
java -jar target/resume-api.jar
# API available at http://localhost:8080/api/resume
```

> **Requires:** Java 17+, Maven 3.6+

### 2. Frontend

```bash
cd frontend
npm install
# .env already points to http://localhost:8080
npm run dev
# App available at http://localhost:5173
```

---

## Deployment

See **[DEPLOYMENT.md](./DEPLOYMENT.md)** for full step-by-step instructions:
- Backend → **AWS EC2** (Ubuntu 22.04)
- Frontend → **Vercel** (or Render)

---

## Customisation

To update resume data, edit **`ResumeService.java`** — no database needed.  
Rebuild the JAR and redeploy it to EC2; the frontend picks up changes automatically.
