# StudyBuddy — Proximity-Based Campus Study Group & Resource Clearinghouse

A full-stack **MERN** micro-networking application enabling college students to form subject-specific exam cram groups, discover relevant cohorts using **MongoDB `2dsphere` geospatial & course-tag indexing**, book campus study pods with atomic overlap prevention, share study resources (notes, PYQs, PDFs), and collaborate in **real-time Socket.IO live note whiteboard rooms**.

> **Local MongoDB only:** Configured by default for `mongodb://localhost:27017/studybuddy` so you can inspect every collection and index directly in **MongoDB Compass**.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 + Vite + JavaScript |
| **UI Library** | Material UI (`@mui/material`, `@mui/icons-material`) with Light/Dark mode |
| **State Management** | Redux Toolkit (`authSlice`, `uiSlice`) |
| **API Data Fetching** | RTK Query (`apiSlice`) with automatic cache invalidation & JWT auth |
| **Backend** | Node.js + Express.js |
| **Database** | Local MongoDB + Mongoose + MongoDB Compass |
| **Authentication** | JWT Bearer tokens with role-based access (`student` & `admin`) |
| **Validation** | Zod request validation middleware |
| **Real-Time** | Socket.IO collaborative live whiteboard & note rooms |
| **API Testing** | Postman collection (`postman/StudyBuddy.postman_collection.json`) |
| **Automated Testing** | Jest + Supertest + Socket.IO Client (backend), Vitest + RTL (frontend), Playwright (E2E) |
| **Deployment** | Dockerfiles + `docker-compose.yml` + Nginx SPA proxy |

---

## Features Derived from the Abstract

1. **Authentication, Roles & Profile Management**
   - JWT registration/login with bcrypt password hashing and Zod validation.
   - Two roles: `student` (forms groups, books pods, shares resources, collaborates in whiteboards) and `admin` (manages campus study pod inventory, moderates cohorts/bookings, monitors campus stats).
   - Editable profile (`name`, `department`, `bio`, `courseTags`, and campus GeoJSON coordinates via building presets, GPS, or interactive radar click).
2. **Proximity-Based Cohort Discovery (`$geoNear` + Course Tags)**
   - Interactive **Campus Proximity Radar** visualizing distance rings, your location, nearby study cohorts, and campus study pods.
   - MongoDB `2dsphere` `$geoNear` aggregation returning exact `distanceMeters`, combined with course-tag matching, radius slider, text search, and private invite-code joining.
3. **Study Groups & Workspaces**
   - Create public or private cohorts (with auto-generated & rotatable `inviteCode`).
   - Edit/delete groups (creator or admin), join/leave groups, view members, exam countdowns, linked study pods, group pod bookings, and shared resources.
4. **Campus Study Pods & Overlap-Free Booking**
   - Real `StudyPod` inventory with building, floor, capacity, amenities, status (`available` / `maintenance`), and `2dsphere` location.
   - Live availability checker & upcoming pod schedule viewer.
   - Atomic `PodSchedule` reservation document prevents overlapping double-bookings on standalone local MongoDB.
5. **Resource Clearinghouse**
   - Cross-cohort searchable hub for **Notes**, **PYQs**, and **PDFs**.
   - Authenticated multipart uploads (PDF, TXT, DOC/DOCX, PNG, JPG) stored outside public static routes and served only to group members.
   - Inline text note creation, editing, full-note preview modal, and deletion.
6. **Real-Time Socket.IO Live Whiteboard Rooms**
   - Authenticated WebSocket handshake (`auth: { token }`) and membership check on every room event.
   - HTML5 drawing canvas (pen, eraser, color palette, brush size, clear board, export PNG).
   - Live **Collaborative Scratchpad** synced in real time and persisted in MongoDB `WhiteboardState`.
   - Live **Saved Notes** feed via `send_note` (persisted to `Resource` clearinghouse and broadcast to all online members).
   - Live online participant presence (`member_joined`, `member_left`).
7. **Campus Admin Console**
   - KPI overview (students, open/private groups, available/maintenance pods, active bookings, resources).
   - Full CRUD for campus study pods, plus cohort/booking moderation and student directory tables.

---

## Project Structure

```text
studybuddy/
├── package.json                          # Convenience root scripts
├── docker-compose.yml                    # Full-stack Docker setup (Mongo + Server + Client)
├── playwright.config.js                  # Playwright E2E configuration
├── e2e/studybuddy.spec.js                # Playwright end-to-end tests
├── postman/
│   └── StudyBuddy.postman_collection.json
├── server/
│   ├── Dockerfile
│   ├── .env.example
│   ├── server.js                         # Startup + index initialization
│   ├── uploads/                          # Authenticated file storage (non-public)
│   ├── tests/api.test.js                 # Jest + Supertest + Socket.IO tests
│   └── src/
│       ├── app.js                        # Express + Socket.IO factory
│       ├── seed.js                       # Idempotent demo data seeder
│       ├── config/db.js                  # Local MongoDB connection
│       ├── validators/schemas.js         # Zod schemas
│       ├── middleware/                   # auth, requireRole, validate, upload, errorHandler
│       ├── models/                       # Student, StudyGroup, StudyPod, PodBooking, PodSchedule, Resource, WhiteboardState
│       ├── controllers/                  # auth, group, pod, resource, admin
│       ├── routes/                       # auth, group, pod, resource, admin
│       ├── socket/whiteboardSocket.js    # Socket.IO collaborative rooms
│       └── utils/                        # asyncHandler, geo
└── client/
    ├── Dockerfile
    ├── nginx.conf
    ├── .env.example
    ├── vite.config.js
    └── src/
        ├── theme.js                      # MUI light/dark theme
        ├── constants/campus.js           # Presets & formatters
        ├── services/socket.js            # Socket.IO client helper
        ├── store/                        # store, authSlice, uiSlice, apiSlice (RTK Query)
        ├── components/                   # AppLayout, CampusRadarMap, CourseTagInput, StatCard, EmptyState
        └── pages/                        # Login, Register, Dashboard, Discover, MyGroups, GroupDetail, Whiteboard, Pods, Resources, Profile, AdminDashboard
```

---

## Quick Start (Local Development)

### 1. Prerequisites
- **Node.js 18.18+** (tested on Node v26)
- **MongoDB Community Server** running locally on port `27017`
- **MongoDB Compass** (optional GUI to inspect `mongodb://localhost:27017/studybuddy`)

### 2. Environment Configuration

Copy the example env files if `.env` does not already exist:

```powershell
# Backend
Copy-Item server\.env.example server\.env

# Frontend (optional; Vite proxy handles /api and /socket.io automatically in dev)
Copy-Item client\.env.example client\.env
```

Edit `server/.env` and ensure `JWT_SECRET` is at least 32 characters:

```env
MONGODB_URI=mongodb://localhost:27017/studybuddy
PORT=5000
NODE_ENV=development
JWT_SECRET=replace_with_a_private_random_secret_at_least_32_characters
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
UPLOAD_DIR=uploads
MAX_UPLOAD_MB=10
```

### 3. Install Dependencies

```powershell
npm --prefix server install
npm --prefix client install
```

### 4. Seed Demo Data (Recommended)

```powershell
npm run seed
```

Demo accounts created in local MongoDB:

| Role | Email | Password |
|---|---|---|
| **Student** | `asha@campus.edu` | `StudyBuddy#2026` |
| **Student** | `rohan@campus.edu` | `StudyBuddy#2026` |
| **Student** | `meera@campus.edu` | `StudyBuddy#2026` |
| **Admin** | `admin@campus.edu` | `AdminBuddy#2026` |

Private demo cohort invite code (MATH): `MATH2026`

### 5. Run Both Servers

Open two terminals in the project root:

```powershell
# Terminal 1 — Backend API + Socket.IO (http://localhost:5000)
npm run dev:server

# Terminal 2 — React + Vite Frontend (http://localhost:5173)
npm run dev:client
```

---

## MongoDB Compass Inspection

Connect MongoDB Compass to `mongodb://localhost:27017`, open the `studybuddy` database, and inspect:
- `students` (`location: 2dsphere`, `courseTags/department: text`)
- `studygroups` (`location: 2dsphere`, `courseTag/subject/groupName: text`)
- `studypods` (`location: 2dsphere`, `code: unique`)
- `podbookings` (group pod reservations)
- `podschedules` (atomic overlap-prevention calendar)
- `resources` (notes, PYQs, PDF metadata & text index)
- `whiteboardstates` (persisted whiteboard strokes & live scratchpad)

> GeoJSON points always use **`[longitude, latitude]`** order.

---

## REST API Summary

| Module | Endpoints |
|---|---|
| **Health** | `GET /api/health` |
| **Auth** | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `PATCH /api/auth/me` |
| **Groups** | `GET /api/groups/nearby`, `GET /api/groups/mine`, `POST /api/groups`, `POST /api/groups/join-by-code`, `GET/PATCH/DELETE /api/groups/:id`, `POST /api/groups/:id/join`, `POST /api/groups/:id/leave`, `POST /api/groups/:id/regenerate-invite`, `GET /api/groups/:id/resources`, `GET /api/groups/:id/whiteboard` |
| **Pods & Bookings** | `GET /api/pods`, `POST /api/pods` (admin), `GET /api/pods/:id`, `PATCH/DELETE /api/pods/:id` (admin), `GET /api/pods/:podId/schedule`, `GET /api/pods/availability`, `POST /api/pods/bookings`, `GET /api/pods/bookings/mine`, `GET /api/pods/bookings/group/:groupId`, `PATCH /api/pods/bookings/:id/cancel` |
| **Resources** | `GET /api/resources`, `POST /api/resources/notes`, `POST /api/resources/upload`, `GET /api/resources/group/:groupId`, `GET /api/resources/:id/download`, `PATCH /api/resources/:id`, `DELETE /api/resources/:id` |
| **Admin** | `GET /api/admin/overview`, `GET /api/admin/groups`, `GET /api/admin/bookings`, `GET /api/admin/students` |

### Socket.IO Events
- `join_group` → emits `room_state` (strokes, sharedPad, online members) & broadcasts `member_joined`
- `draw_line` → relays stroke & persists latest segments to MongoDB
- `update_pad` → broadcasts `pad_updated` & debounces MongoDB save
- `clear_board` → clears board for all room participants
- `send_note` → persists `Resource` (`fileType: "note"`) & broadcasts note to room
- `leave_group` / `disconnecting` → broadcasts `member_left`

---

## Testing

### Backend (Jest + Supertest + Socket.IO)
Uses an isolated local database `mongodb://localhost:27017/studybuddy_test`:
```powershell
npm run test:server
```

### Frontend (Vitest + React Testing Library)
```powershell
npm run test:client
```

### Production Build Check
```powershell
npm run build:client
```

### Playwright E2E
With Playwright installed (`npm i -D @playwright/test && npx playwright install chromium`):
```powershell
npx playwright test
```

### Postman
Import `postman/StudyBuddy.postman_collection.json`. Run **Login (saves token)** first — the collection automatically stores `token` and `groupId` variables for subsequent requests.

---

## Docker Deployment

```powershell
docker compose up --build
```
- Frontend (Nginx): `http://localhost:8080`
- Backend API & Socket.IO: `http://localhost:5000`
- MongoDB: `mongodb://localhost:27017`

> Update `JWT_SECRET` in `docker-compose.yml` before deploying outside local development.
