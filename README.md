# CareerVerse

CareerVerse is a full-stack career guidance and college discovery platform built with React, Express, and MySQL. It helps students explore academic streams, take multi-category career assessments, discover nearby colleges on an interactive map, track exam/admission events, and manage profiles — alongside a role-protected admin portal.

## Features

- **Authentication & Security**
  - Email/password signup and login with JWT & HTTP-only cookies
  - Google Sign-In (OAuth 2.0)
  - OTP-based verification and Forgot Password email flow (SMTP / Nodemailer)
- **Career Exploration**
  - Dedicated stream guides for **Science**, **Commerce**, **Technology**, **Arts**, and **Design**
  - Career path mapping and stream-specific recommendations
- **Career Assessment System**
  - Multi-category assessment sessions (`school`, `college`, `professional`)
  - Automatic stream scoring, top recommendations, confidence levels, and saved results
- **College Finder & Interactive Map**
  - Location-based nearby college search with radius filtering (Leaflet & Google Maps integration)
  - Filters by stream/path, college type, and ownership (government/private)
  - Bulk college dataset support (`College.csv`, `College.cleaned.csv`)
- **Personalized Dashboard & Timeline Tracker**
  - Manage personal events, exams, scholarships, registrations, and deadlines
  - User profile management (academic performance, interests, preferences)
- **Admin Portal** (`/admin`)
  - Dashboard analytics for users, colleges, and test sessions
  - CRUD management for users, colleges, and assessment monitoring (role-based access control)

## Tech Stack

- **Frontend:** React 18, React Router 6, Tailwind CSS, DaisyUI, Chart.js (`react-chartjs-2`), Leaflet (`react-leaflet`), `@googlemaps/js-api-loader`, Motion, Lucide React, React Toastify
- **Backend:** Node.js (ES Modules), Express 4, MySQL (`mysql2`), JWT, `bcryptjs`, `google-auth-library`, Nodemailer, `csv-parse`, `dotenv`

## Project Structure

```text
├── public/                 # Static assets
├── src/                    # React frontend
│   ├── components/         # Reusable UI, maps, dashboard, and timeline components
│   ├── layout/             # User and Admin layouts
│   ├── pages/              # Stream pages (arts, commerce, design, science, technology), auth, profile, admin
│   ├── config/             # API configuration
│   └── utils/              # Helper utilities and API clients
├── server/                 # Express + MySQL backend
│   ├── config/             # Environment configuration
│   ├── controllers/        # Route controllers
│   ├── db/                 # MySQL pool and automatic schema setup
│   ├── middleware/         # Auth and admin role middleware
│   ├── routes/             # API routes (auth, user, colleges, events, career-test, admin)
│   ├── scripts/            # Database setup and CSV import scripts
│   └── data/               # Seed/question scripts and CSV files
├── College.csv             # Raw college dataset
├── College.cleaned.csv     # Cleaned college dataset
├── .env.example            # Frontend environment template
└── test-api.ps1            # PowerShell script for testing backend endpoints
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MySQL server running locally (or remotely)

### 1. Clone the repository

```bash
git clone https://github.com/tanishqpatil930/Major-Project.git
cd Major-Project
```

### 2. Configure environment variables

Create `.env` files from the provided templates (do not commit your `.env` files):

- **Frontend** (`.env` in the project root, based on `.env.example`):
  ```env
  REACT_APP_API_BASE=http://localhost:5000
  REACT_APP_GOOGLE_CLIENT_ID=your_google_oauth_client_id.apps.googleusercontent.com
  REACT_APP_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
  ```
- **Backend** (`server/.env`, based on `server/.env.example`):
  ```env
  PORT=5000
  MYSQL_HOST=localhost
  MYSQL_PORT=3306
  MYSQL_USER=root
  MYSQL_PASSWORD=your_mysql_password
  MYSQL_DATABASE=ansh
  JWT_SECRET=change_this_secret
  FRONTEND_URL=http://localhost:3000
  GOOGLE_CLIENT_ID=your_google_oauth_client_id.apps.googleusercontent.com
  SMTP_HOST=
  SMTP_PORT=587
  SMTP_USER=
  SMTP_PASS=
  SMTP_FROM="CareerVerse <no-reply@careerverse.local>"
  ```

### 3. Install dependencies & run

**Backend (runs on port `5000`):**

```bash
cd server
npm install
npm run dev
```

On startup, the backend automatically initializes the required MySQL database and tables (`users`, `email_otps`, `password_resets`, `user_profiles`, `events`, `colleges`, and the `career_*` assessment tables).

Optionally import college data from CSV:

```bash
npm run import:colleges
```

**Frontend (runs on port `3000`):**

In a separate terminal from the project root:

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 4. Set up an Admin user

See [ADMIN_SETUP.md](./ADMIN_SETUP.md) for instructions on promoting a registered user to `admin` and accessing `/admin`.

## Key API Endpoints

| Prefix | Description |
|---|---|
| `GET /api/health` | Server and database health check |
| `GET /api/config/public` | Public client configuration (Google Client ID / Maps key) |
| `/api/auth/*` | Registration, login, Google OAuth, logout, password reset, current user |
| `/api/user/*` | User profile management |
| `/api/colleges/*` | College listing, stream filters, and nearby college search (`/api/colleges/near`) |
| `/api/events/*` | Personal timeline events and deadlines |
| `/api/career-test/*` | Career assessment sessions, answers, and results |
| `/api/admin/*` | Protected admin endpoints for users, colleges, tests, and analytics |

You can test core API endpoints on Windows with:

```powershell
./test-api.ps1
```

## Additional Documentation

- [ADMIN_SETUP.md](./ADMIN_SETUP.md) — Admin portal setup and SQL queries
- [FINAL_SUMMARY.md](./FINAL_SUMMARY.md) — Summary of API fixes and verification notes
- [COOP_FIX_COMPLETE.md](./COOP_FIX_COMPLETE.md) — Google Sign-In COOP header fix details
- [FIX_COMPLETE.md](./FIX_COMPLETE.md) — Nearby colleges & port configuration notes
- [NEARBY_COLLEGES_FIX.md](./NEARBY_COLLEGES_FIX.md) — Nearby colleges troubleshooting guide
