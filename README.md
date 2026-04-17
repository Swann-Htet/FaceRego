# FaceRego — AI-Powered Student Face Recognition System

> A multi-service web application that lets students **register with face photos** and **log in using only their face** — no passwords needed.

**Design**: White `#FFFFFF` + Red `#E53935` · **Font**: Space Grotesk · **Style**: Minimal & modern

---

## Languages & Technologies Used

| Layer | Language / Framework | Purpose |
|-------|---------------------|---------|
| **Frontend** | **JavaScript** — React 18 + Vite | Single-page UI (webcam capture, face overlay) |
| **Styling** | **CSS** — Tailwind CSS 3.4 | Utility-first responsive design |
| **Backend API** | **JavaScript** — Node.js + Express 4 | REST API, file uploads, business logic |
| **Face Service** | **Python 3** — Flask | AI face encoding & matching (dlib / face-recognition) |
| **Database** | **SQL** — MySQL 5.7.8+ | Student records & face encoding storage (JSON column) |
| **Reverse Proxy** | **Nginx** | Route traffic, serve static files, security headers |

### Key Libraries

| Library | Service | Role |
|---------|---------|------|
| `@vladmandic/face-api` | Frontend (CDN) | Real-time face detection & 68-point landmark extraction in browser |
| `react-webcam` | Frontend | Camera access & frame capture |
| `face-recognition` + `dlib` | Python | 128-dimensional face encoding (HOG + CNN model) |
| `multer` | Backend | Multipart file upload handling (student photos) |
| `mysql2` | Backend | MySQL connection pooling |
| `axios` | Backend + Frontend | HTTP communication between services |
| `express-rate-limit` | Backend | API throttling (100 req / 15 min) |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         Nginx (Reverse Proxy)                   │
│         face.skillfusion.tech                                   │
│   /           → React Dev Server   (port 5174)                  │
│   /api/*      → Express Backend    (port 3001)                  │
│   /uploads/*  → Express Backend    (port 3001)                  │
└────────┬──────────────────────┬─────────────────────────────────┘
         │                      │
         ▼                      ▼
┌─────────────────┐   ┌──────────────────┐
│   Frontend       │   │   Backend (API)   │
│   React + Vite   │   │   Node / Express  │
│   Port 5174      │   │   Port 3001       │
│                  │   │                   │
│  • Webcam        │   │  • /api/students  │
│  • Face overlay  │   │  • /api/auth      │
│  • Pose guide    │   │  • /uploads       │
└─────────────────┘   └────────┬──────────┘
                               │  HTTP (base64 images)
                               ▼
                      ┌──────────────────┐
                      │  Face Service     │
                      │  Python / Flask   │
                      │  Port 5001        │
                      │                   │
                      │  • /encode-batch  │
                      │  • /login-scan    │
                      └──────────────────┘
                               │
                               ▼
                      ┌──────────────────┐
                      │     MySQL DB      │
                      │   `students`      │
                      │   table           │
                      └──────────────────┘
```

---

## How It Works

### Registration Flow (step by step)

```
1. User enters Student ID + Full Name
                │
                ▼
2. Webcam opens with face-api.js overlay
   AI detects face → draws 68-point landmarks
   Calculates YAW (left/right) and PITCH (up/down)
                │
                ▼
3. User captures 4 face photos (guided by AI):
   📸 Front  → yaw 0.38–0.62, pitch > 0.44
   📸 Left   → yaw > 0.57
   📸 Right  → yaw < 0.43
   📸 Up     → pitch < 0.52, yaw 0.35–0.65
   (3-second countdown auto-captures when pose is correct)
                │
                ▼
4. Frontend sends all 4 photos + info
   → POST /api/students/register (multipart/form-data)
                │
                ▼
5. Backend (Node.js):
   • Validates inputs & checks student_id uniqueness
   • Multer saves photos to /uploads/students/<uuid>.jpg
   • Reads saved photos → converts to base64
   • Sends base64 images → Python face service
                │
                ▼
6. Python Face Service (/encode-batch):
   • Detects exactly 1 face per image
   • Generates 128-dimensional encoding per face (dlib CNN)
   • Returns array of 4 encoding vectors
                │
                ▼
7. Backend stores in MySQL:
   • student_id, name, 4 photo paths
   • face_encoding = JSON array of 4 × 128-dim vectors
   • Responds 201 Created
                │
                ▼
8. Frontend shows "Registration Complete" ✓
```

### Login Flow (step by step)

```
1. User faces the webcam on Login page
                │
                ▼
2. User clicks "Scan Face"
   Frontend captures a single frame → base64
                │
                ▼
3. Frontend sends the image
   → POST /api/auth/login { image: "<base64>" }
                │
                ▼
4. Backend (Node.js):
   • Fetches ALL students + their face_encoding from MySQL
   • Sends live image + all student encodings → Python service
                │
                ▼
5. Python Face Service (/login-scan):
   • Encodes the live frame → 128-dim vector
   • Compares against EVERY stored encoding of EVERY student
   • Calculates Euclidean distance for each comparison
   • Tracks the minimum distance
                │
                ▼
6. Matching Decision:
   distance < 0.45  →  ✅ MATCH (access granted)
   distance ≥ 0.45  →  ❌ NO MATCH (access denied)
                │
                ▼
7. Backend responds:
   • Match   → 200 { student_id, name, "Welcome, ...!" }
   • No match → 401 { "Face not recognized" }
                │
                ▼
8. Frontend displays:
   • Green "Access Granted" screen with student name
   • Red "Access Denied" error message
```

### Face Matching — The Math

Each face is encoded as a **128-dimensional vector** by dlib's CNN model.

During login, the system computes the **Euclidean distance** between the live face and every stored encoding:

$$d = \| \vec{v}_{live} - \vec{v}_{stored} \|_2$$

| Distance | Result |
|----------|--------|
| `d < 0.45` | **MATCH** — access granted |
| `d ≥ 0.45` | **NO MATCH** — access denied |

The system checks all 4 stored poses (front, left, right, up) per student and picks the **smallest distance** — this makes recognition robust even if the user's current angle doesn't perfectly match one pose.

---

## Database Schema

```sql
CREATE TABLE students (
    id            INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    student_id    VARCHAR(50)  UNIQUE NOT NULL,
    name          VARCHAR(100) NOT NULL,
    front_photo   VARCHAR(255),
    left_photo    VARCHAR(255),
    right_photo   VARCHAR(255),
    up_photo      VARCHAR(255),
    face_encoding JSON,          -- [[128 floats], [128 floats], [128 floats], [128 floats]]
    created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_student_id (student_id)
) ENGINE=InnoDB CHARSET=utf8mb4;
```

---

## Project Structure

```
FaceRego/
├── database/
│   └── schema.sql                ← MySQL table definition
│
├── face-service/                 ← Python / Flask  (port 5001)
│   ├── app.py                    ← Flask routes: /encode, /encode-batch, /login-scan
│   ├── requirements.txt
│   └── utils/
│       └── face_utils.py         ← dlib face encoding & matching logic
│
├── backend/                      ← Node.js / Express  (port 3001)
│   ├── src/
│   │   ├── app.js                ← Express server setup
│   │   ├── config/database.js    ← MySQL connection pool
│   │   ├── controllers/
│   │   │   ├── studentController.js  ← Registration logic
│   │   │   └── authController.js     ← Face login logic
│   │   ├── middleware/upload.js  ← Multer config (5 MB, JPEG/PNG/WebP)
│   │   └── routes/
│   │       ├── studentRoutes.js
│   │       └── authRoutes.js
│   ├── uploads/students/         ← Saved face photos
│   └── package.json
│
├── frontend/                     ← React + Tailwind  (port 5174)
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── src/
│       ├── main.jsx              ← React entry point
│       ├── App.jsx               ← Router (Login / Register pages)
│       ├── index.css             ← Tailwind + custom styles
│       ├── services/api.js       ← Axios HTTP client
│       ├── utils/faceOverlay.js  ← face-api.js loader & landmark drawing
│       ├── components/
│       │   └── Navbar.jsx
│       └── pages/
│           ├── LoginPage.jsx     ← Face scan login
│           └── RegisterPage.jsx  ← 3-step registration wizard
│
└── nginx/
    └── face.skillfusion.tech.conf  ← Reverse proxy config
```

---

## Setup — Step by Step

### Prerequisites

| Tool | Version | Why |
|------|---------|-----|
| **Node.js** | 18+ | Backend API + Frontend build |
| **Python** | 3.8+ | Face recognition service |
| **MySQL** | 5.7.8+ | Database (needs JSON column support) |
| **cmake** | latest | Required to compile dlib (C++ library) |

### Step 1 — Create the Database

```bash
mysql -u root -p < database/schema.sql
```

This creates the `facerego` database and the `students` table.

### Step 2 — Start the Python Face Service

```bash
cd face-service

# Create virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install cmake first (needed to compile dlib)
pip install cmake

# Install all dependencies
pip install -r requirements.txt

# Start the service
python app.py
# → Running on http://localhost:5001
```

> **Note**: Building dlib from source can take several minutes.  
> On Ubuntu/Debian: `sudo apt install libdlib-dev` to speed it up.

### Step 3 — Start the Backend API

```bash
cd backend

# Configure environment
cp .env.example .env
# Edit .env → set DB_PASSWORD, DB_HOST, etc.

# Install dependencies
npm install

# Start server
npm run dev
# → Running on http://localhost:3001
```

### Step 4 — Start the Frontend

```bash
cd frontend

# Install dependencies
npm install

# Start dev server
npm run dev
# → Open http://localhost:5174
```

### Step 5 — (Production) Configure Nginx

Copy `nginx/face.skillfusion.tech.conf` to your Nginx sites, then:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

## API Endpoints

### Backend (Express — port 3001)

| Method | Route | Description |
|--------|-------|-------------|
| `POST` | `/api/students/register` | Register student with 4 face photos (multipart) |
| `GET`  | `/api/students` | List all registered students |
| `POST` | `/api/auth/login` | Face recognition login (JSON: base64 image) |
| `GET`  | `/health` | Health check |

### Face Service (Flask — port 5001)

| Method | Route | Description |
|--------|-------|-------------|
| `POST` | `/encode` | Encode a single face image → 128-dim vector |
| `POST` | `/encode-batch` | Encode 4 pose images at once (registration) |
| `POST` | `/login-scan` | Compare live face against all stored encodings |
| `GET`  | `/health` | Health check |
| Login | Face does not match any student | "Face not recognized. Access denied." |

---

## Security Notes

- Student IDs are sanitized server-side (alphanumeric + `-_` only)
- File uploads are validated by MIME type and limited to 5 MB each
- API rate-limited to 100 requests per 15 minutes per IP
- SQL queries use parameterized statements (no injection risk)
- Face encodings are never returned to the frontend
