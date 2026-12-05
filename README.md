<div align="center">

# PathKhojo — Autonomous AI Job & Career Navigator

**A production-grade full-stack hiring, ATS intelligence, and career platform built with React 19, Express 5, MongoDB, and Google Gemini AI.**

[![Live Platform](https://img.shields.io/badge/Live-pathkhojo.sickykumar.in-10b981?style=for-the-badge)](https://pathkhojo.sickykumar.in)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=black)](https://tailwindcss.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-AI-F97316?style=for-the-badge&logo=googlegemini&logoColor=white)](https://deepmind.google/technologies/gemini/)

[**Visit Live App**](https://pathkhojo.sickykumar.in) · [**Author Portfolio**](https://sickykumar.in) · [**Report Bug**](https://github.com/sickykumar/job_portal_new/issues)

</div>

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/34c30e26-e726-43fc-baba-7f9e6757e4fd" />


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/320ea967-ed26-4263-bb99-82acd906c131" />


<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/4083fbad-1d0d-45b8-92ec-4286b306ccf3" />

---

## Overview

**PathKhojo** ("पाथ खोजो") connects **Candidates**, **Recruiters**, and **Super Admins** inside a role-isolated hiring ecosystem. It pairs an AI-powered career suite (ATS Resume Checker, AI Career Coach, Resume Center) with recruiter pipeline tools, hackathons, internships, skill quizzes, and automated email/calendar workflows.

---

## Key Features by Role

| Role | Capabilities |
| --- | --- |
| **Candidate** | Browse & filter Jobs, Internships, Hackathons, and Skill Quizzes; one-click apply; track application status; manage Resume Center; subscribe to Job Alerts; use ATS Resume Checker & AI Career Coach |
| **Recruiter** | Create & manage company profiles; post & edit job listings; track applicants across stages (`pending` → `shortlisted` → `interview` → `accepted` / `hired` / `rejected`); schedule interviews with ICS calendar invites; send candidate broadcasts |
| **Super Admin** | Isolated governance dashboard (`isSuperAdmin: true`); platform oversight, company/user moderation, and real-time security breach alerting |

---

## Core Engineering Highlights

### 1. Security & Validation
- **Role-Isolated Guards:** Strict JWT authentication, role-based middleware, and IDOR protection across Candidate, Recruiter, and Super Admin endpoints.
- **Input & HTTP Hardening:** Request contracts validated with **Zod**, protected by **Helmet**, **CORS**, and **express-rate-limit**.
- **Security Breach Alerting:** Unauthorized or brute-force admin access attempts trigger immediate email alerts with IP, timestamp, and user-agent context.

### 2. Google Gemini AI Suite
- **ATS Resume Checker:** Parses uploaded PDF resumes (`pdf-parse-fork`) to compute job match scores and highlight skill gaps.
- **AI Career Coach:** Interactive mock interview preparation, salary negotiation guidance, and STAR framework coaching.
- **Multi-Model Fallback:** Resilient model routing (`@google/genai`) with rate-limit handling.

### 3. Cold-Start Immunity & Observability
- **Keep-Alive Daemon:** Periodic background health ping (`utils/keepAlive.js`) to reduce free-tier server sleep.
- **Frontend Warmup Banner:** `ServerWarmupBanner.jsx` polls `/api/health` and keeps users informed if the backend is waking up.

### 4. Modular Email System
Built with **Nodemailer** and **Resend** under `Backend/emailTemplates/`:
- OTP verification & password recovery (`authOtp.template.js`)
- Candidate & recruiter onboarding (`registrationWelcome.template.js`)
- Instant job alerts (`jobAlert.template.js`) & newsletter digest (`newsletterWelcome.template.js`)
- Recruiter broadcasts (`recruiterBroadcast.template.js`)
- Login & breach security alerts (`loginSecurityAlert.template.js`, `securityBreachAlert.template.js`)

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, React Router 7, TanStack Query, Tailwind CSS, Framer Motion, Lucide React, Axios |
| **Backend** | Node.js, Express 5, Mongoose 9, Zod 4, JWT, Bcryptjs, Helmet, Multer, Cloudinary |
| **AI & Docs** | `@google/genai`, `pdf-parse-fork` |
| **Email & Testing** | Nodemailer, Resend, Vitest, Supertest |

---

## Project Structure

```text
job_portal_new/
├── Backend/
│   ├── config/          # Database, Cloudinary & OAuth setup
│   ├── controllers/     # Auth, Jobs, Companies, Applications, ATS, AI, Admin
│   ├── emailTemplates/  # Modular HTML email templates
│   ├── middlewares/     # Auth, role guards, Multer upload, rate limiting
│   ├── models/          # Mongoose schemas (User, Job, Company, Application, etc.)
│   ├── routes/          # Express REST API routes
│   └── utils/           # Zod validators, Keep-Alive, Calendar ICS, Mailer
└── frontend/
    ├── public/          # Static assets, manifests, robots.txt, sitemap.xml
    └── src/
        ├── components/  # Reusable UI, tables, modals, warmup banner
        ├── context/     # Auth & theme context
        ├── hooks/       # Custom React Query & data hooks
        └── pages/       # Candidate, Recruiter, AI & Super Admin pages
```

---

## Quick Start (Local Development)

### Prerequisites
- Node.js `v18+` or `v20+`
- MongoDB Atlas URI
- Google Gemini API Key

### 1. Clone the repository

```bash
git clone https://github.com/sickykumar/job_portal_new.git
cd job_portal_new
```

### 2. Backend setup

```bash
cd Backend
npm install
cp .env.example .env
# Add your MONGODB_URI, JWT_SECRET, GEMINI_API_KEY, and SMTP/Resend credentials
npm run dev
```

Run backend tests:

```bash
npm test
```

### 3. Frontend setup

```bash
cd ../frontend
npm install
npm run dev
```

- Backend API: `http://localhost:5000`
- Frontend Dev Server: `http://localhost:5173`

---

## Environment Variables (`Backend/.env`)

| Variable | Description | Example |
| --- | --- | --- |
| `PORT` | API server port | `5000` |
| `MONGODB_URI` | MongoDB Atlas connection string | `mongodb+srv://...` |
| `JWT_SECRET` | Secret key for JWT signing | `your_secret_key` |
| `GEMINI_API_KEY` | Google Gemini API key | `your_gemini_key` |
| `DEVELOPER_EMAIL` | Security alert recipient | `connect@sickykumar.in` |
| `SMTP_USER` | Nodemailer sender email | `your_email@gmail.com` |
| `SMTP_PASS` | Nodemailer app password | `your_app_password` |
| `CLIENT_URL` | Allowed frontend CORS origin | `https://pathkhojo.sickykumar.in` |

---

## Author & License

Created by **[Sicky Kumar](https://sickykumar.in)** · Live at **[pathkhojo.sickykumar.in](https://pathkhojo.sickykumar.in)** · Contact: [connect@sickykumar.in](mailto:connect@sickykumar.in)
