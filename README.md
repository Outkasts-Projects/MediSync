# 🏥 MediSync

> Connecting Healthcare. Simplifying Access. Empowering Patients.

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)

## 📖 Overview

MediSync is a centralized digital healthcare platform designed
to bridge the gap between patients, doctors, and healthcare
institutions.

The platform aims to streamline healthcare operations through
digital medical records, appointment scheduling, electronic
prescriptions, and secure doctor-to-doctor collaboration.

By bringing fragmented healthcare information into a unified
ecosystem, MediSync aims to improve accessibility, continuity
of care, and operational efficiency.

## 🎯 Problem Statement

Healthcare systems often suffer from fragmented patient records,
manual documentation, inefficient appointment management, and
limited communication between healthcare providers.

Patients frequently need to carry physical medical records when
visiting different doctors or hospitals, making it difficult for
healthcare professionals to access relevant medical histories.

MediSync aims to address these challenges through a secure,
accessible, and interconnected digital healthcare ecosystem.

## ✨ Planned Features

### 👤 Patient Portal

- Centralized digital medical records
- Online appointment booking
- Access to digital prescriptions
- Medical history tracking
- Doctor and hospital discovery
- Consent-based medical record sharing

### 🩺 Doctor Portal

- Patient medical history access
- Digital prescription generation
- Appointment management
- Doctor-to-doctor collaboration
- ICD-10-based diagnosis documentation
- Patient treatment history management

### 🏥 Hospital Portal

- Hospital profile management
- Doctor and department management
- Appointment administration
- Role-based staff management
- Healthcare operations dashboard

### 🔐 Authentication & Security

- JWT-based authentication
- Custom Django user model
- Role-based access control
- Doctor and hospital verification
- Secure password hashing
- Patient consent management
- Medical record access auditing

## 🛠️ Technology Stack

| Category | Technology |
|----------|------------|
| Frontend | Next.js, React, TypeScript |
| Backend | Python, Django |
| REST API | Django REST Framework |
| Database | PostgreSQL (planned) |
| Authentication | JWT, Django AbstractUser |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| Container Registry | GitHub Container Registry |
| CI/CD | Jenkins |
| Reverse Proxy | Nginx |
| API Testing | Postman |
| Version Control | Git & GitHub |

## 🏗️ Target System Architecture

```mermaid
flowchart TD
    U[Patients / Doctors / Hospital Admins]
    U --> N[Nginx Reverse Proxy]
    N --> F[Next.js Frontend]
    N --> B[Django REST API]
    F --> B
    B --> A[Authentication & Authorization]
    B --> P[Patient Management]
    B --> D[Doctor Management]
    B --> H[Hospital Management]
    B --> AP[Appointment Management]
    B --> PR[Prescription Management]
    A --> DB[(PostgreSQL)]
    P --> DB
    D --> DB
    H --> DB
    AP --> DB
    PR --> DB
```

## 📂 Repository Structure

The project follows a monorepo architecture.

```text
MediSync/
├── backend/
│   ├── config/
│   ├── manage.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   ├── Dockerfile
│   └── .dockerignore
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Ensure the following tools are installed:

- Git
- Docker
- Python 3.13
- Node.js 22
- npm

Python and Node.js are only required for running the application
directly without Docker.

### Clone the Repository

```bash
git clone <repository-url>
cd MediSync
```

### Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment.

Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Linux / macOS:

```bash
source venv/bin/activate
```

Install dependencies and initialize the database:

```bash
pip install -r requirements.txt

python manage.py migrate

python manage.py runserver
```

Backend URL: http://localhost:8000

### Frontend Setup

```bash
cd frontend

npm ci

npm run dev
```

Frontend URL: http://localhost:3000

## 🐳 Running with Docker

### Build the Backend Image

From the repository root:

```bash
docker build -t medisync-backend ./backend
```

### Run the Backend Container

```bash
docker run -d --name medisync-backend -p 8000:8000 medisync-backend
```

Apply database migrations:

```bash
docker exec medisync-backend python manage.py migrate
```

### Build the Frontend Image

```bash
docker build -t medisync-frontend ./frontend
```

### Run the Frontend Container

```bash
docker run -d --name medisync-frontend -p 3000:3000 medisync-frontend
```

### Application Endpoints

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8000 |
| Django Admin | http://localhost:8000/admin |

Docker Compose integration and persistent PostgreSQL storage
are planned for a subsequent development cycle.

## ⚙️ DevOps & CI/CD

MediSync aims to incorporate modern DevOps practices to ensure
consistent development environments, automated testing, and
reliable application delivery.

The planned CI/CD workflow includes:

```mermaid
flowchart LR
    A[Developer] --> B[GitHub]
    B --> C[Jenkins]
    C --> D[Build & Test]
    D --> E[Docker Build]
    E --> F[GHCR]
    F --> G[Deployment]
```

- Automated application builds
- Continuous integration and testing
- Docker-based development environments
- Centralized container image management
- Automated deployment pipelines

## 📅 Development Roadmap

The project follows an Agile development methodology,
organized into four iterative development cycles.

### Cycle 1 — Foundation & Authentication

- [x] Initialize project repository
- [x] Initialize Next.js frontend
- [x] Initialize Django backend
- [x] Create frontend Dockerfile
- [x] Create backend Dockerfile
- [ ] Configure PostgreSQL
- [ ] Implement custom user model
- [ ] Implement JWT authentication
- [ ] Implement role-based authorization
- [ ] Configure Docker Compose

### Cycle 2 — Healthcare Management

- [ ] Patient profile management
- [ ] Doctor profile management
- [ ] Hospital management
- [ ] Doctor verification
- [ ] Appointment booking
- [ ] Appointment scheduling

### Cycle 3 — Medical Records & Collaboration

- [ ] Digital medical records
- [ ] Electronic prescriptions
- [ ] ICD-10 integration
- [ ] Doctor-to-doctor collaboration
- [ ] Patient consent management
- [ ] Medical record access logging

### Cycle 4 — Integration & Deployment

- [ ] Frontend and backend integration
- [ ] Automated testing
- [ ] Jenkins CI/CD integration
- [ ] GHCR integration
- [ ] Nginx configuration
- [ ] Security testing
- [ ] Cloud deployment
- [ ] Project documentation

## 🔒 Security & Privacy

MediSync is designed with healthcare data sensitivity in mind.

The project aims to implement secure authentication,
resource-level authorization, consent-based data sharing,
and access auditing.

Contributors must not commit:

- Environment variables
- Database credentials
- API keys
- JWT signing secrets
- Real patient information

## 👥 Development Team

MediSync is collaboratively developed by a team of four
developers with a shared vision of improving digital
healthcare accessibility and interoperability.

## ⚠️ Disclaimer

MediSync is currently an educational and experimental
healthcare software project under active development.

It is not intended for clinical use, medical diagnosis,
or the storage of real patient information without
appropriate security, privacy, and regulatory assessments.

---

<p align="center">
  <b>MediSync — Building a More Connected Healthcare Ecosystem</b>
</p>
