# WashFlow 🚗💦

[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge&logo=yolo&logoColor=black)](https://github.com/ultralytics/ultralytics)
[![Supabase](https://img.shields.io/badge/Supabase-Database%20%26%20Realtime-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

**WashFlow** is an intelligent, full-stack Car Wash Point-of-Sale (POS) and Operations Management System. It seamlessly fuses **Edge IoT cameras (ESP32-CAM)**, **Computer Vision (YOLOv8)**, and a **real-time React/Vite dashboard** powered by **Supabase** to automate vehicle detection, streamline wash bay turnover, eliminate revenue leakage, and reconcile financial drawers.

---

## 📌 Table of Contents

- [Key Highlights](#-key-highlights)
- [System Architecture](#-system-architecture)
- [Core Features](#-core-features)
  - [1. Real-Time Vehicle Monitoring & Live Wash Floor](#1-real-time-vehicle-monitoring--live-wash-floor)
  - [2. Point of Sale (POS) & Fast Billing](#2-point-of-sale-pos--fast-billing)
  - [3. Anti-Leakage & Financial Reconciliation Ledger](#3-anti-leakage--financial-reconciliation-ledger)
  - [4. Expense & Petty Cash Management](#4-expense--petty-cash-management)
  - [5. Services & Customer CRM](#5-services--customer-crm)
  - [6. Security, Two-Factor Authentication (2FA) & Audit Logs](#6-security-two-factor-authentication-2fa--audit-logs)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Database Schema & Supabase Setup](#-database-schema--supabase-setup)
- [Installation & Getting Started](#-installation--getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Database Configuration (Supabase)](#1-database-configuration-supabase)
  - [2. Backend Setup (YOLOv8 + FastAPI)](#2-backend-setup-yolov8--fastapi)
  - [3. Frontend Setup (React + Vite)](#3-frontend-setup-react--vite)
  - [4. ESP32-CAM Hardware Configuration](#4-esp32-cam-hardware-configuration)
- [Environment Variables Guide](#-environment-variables-guide)
- [API Reference](#-api-reference)
- [Security & Rate Limiting](#-security--rate-limiting)
- [License](#-license)

---

## 🚀 Key Highlights

- **Automated Vehicle Classification**: Automatically detects and categorizes arriving vehicles into **Car**, **Truck**, **Bus**, or **Motorcycle** using custom-trained YOLOv8 weights.
- **Zero-Latency Realtime Synchronization**: Powered by Supabase Realtime WebSocket subscriptions — incoming camera captures reflect across all floor terminals instantly without page reloads.
- **Auditing & Leakage Prevention**: Automatically contrasts physical camera vehicle counts against recorded POS receipts to pinpoint missed billings and calculate potential revenue leakage.
- **Multi-Tender Reconciliation**: Complete cash drawer, M-Pesa Till, and Card POS breakdown matching income against category-specific operational expenses.
- **Production-Grade Security**: Industry-standard bcrypt password hashing, Supabase TOTP Two-Factor Authentication (2FA), progressive rate limiting to counter brute-force attacks, and immutable audit logging.

---

## 🏗 System Architecture

```
                          +------------------------+
                          |   ESP32-CAM Hardware   |
                          | (Entrance / Bay Lane)  |
                          +-----------+------------+
                                      |
                           HTTP POST Image Capture
                                      v
       +--------------------------------------------------------------+
       |                                                              |
       v                                                              v
+-----------------------+                                  +-----------------------+
|  Python FastAPI Svc   |                                  |   Supabase Storage    |
| (YOLOv8 Inference)    |                                  |  ('vehicle-captures') |
| Model: models/best.pt |                                  +-----------+-----------+
+----------+------------+                                              |
           | Detections (Class, Confidence, BBox)                      |
           +--------------------------+--------------------------------+
                                      |
                                      v
                          +------------------------+
                          |  Supabase PostgreSQL   |
                          | - vehicle_captures     |
                          | - vehicle_detections   |
                          | - audit_logs           |
                          +-----------+------------+
                                      |
                            Realtime CDC / WebSockets
                                      |
                                      v
                          +------------------------+
                          |   React + Vite SPA     |
                          |  (WashFlow Dashboard)  |
                          +------------------------+
```

---

## ⚡ Core Features

### 1. Real-Time Vehicle Monitoring & Live Wash Floor
- **Live Bay Grid**: Monitor bay allocations (`BAY 01`, `BAY 02`, etc.) with dynamic status labels (`Washing`, `Ready`, `Available`).
- **Vehicle Snapshot Feed**: Displays captured vehicle photos with timestamp, assigned bay, detected vehicle class badge, and confidence percentage.
- **Elapsed Service Timers**: Real-time progress bars indicating elapsed time against estimated service duration.
- **Capture Preview Modal**: Full-resolution image inspection with quick-convert action to generate a sale receipt directly from a detection.

### 2. Point of Sale (POS) & Fast Billing
- **Record Sale Modal**: Rapid vehicle check-in with auto-fill from camera capture data (license plate, detected vehicle class).
- **Service Selection**: One-click selection for exterior wash, interior vacuuming, engine degreasing, underwash, ceramic coating, and custom packages.
- **Multi-Payment Support**: Split and tender transactions via:
  - **M-Pesa** (Mobile Money / Till)
  - **Cash** (Physical drawer tracking)
  - **Card** (POS terminal transactions)
- **Digital & Printable Receipts**: Auto-generated branded receipts with tax details, discount deductions, plate numbers, and cashier identification.

### 3. Anti-Leakage & Financial Reconciliation Ledger
- **Foot-Traffic vs. Revenue Funnel**: Compares physical vehicle count detected by camera sensors with completed POS sales to measure **Conversion Efficiency %**.
- **Revenue Leakage Estimator**: Calculates `Unbilled Vehicles × Average Ticket Size` to alert managers of unpaid drive-offs or cash unrecorded by operators.
- **Ledger Metrics**:
  - Gross Recorded Sales
  - Less: Customer Refunds & Reversals
  - Net Collected Revenue
  - Less: Operating Expenses
  - Net Operating Cash Flow & Operating Margin %
- **Audit Reports**: Instant one-click CSV export of reconciliation reports.

### 4. Expense & Petty Cash Management
- Track car wash overheads categorized by **Supplies**, **Utilities**, **Maintenance**, **Payroll**, **Rent**, and **Other**.
- Direct linkage to payment tenders (Cash Drawer, M-Pesa, Card) to ensure end-of-day drawer counts match real cash on hand.

### 5. Services & Customer CRM
- **Customizable Catalog**: Configure service items, pricing, durations, categories, and feature tags.
- **Customer Loyalty Directory**: Track customer visits, total spend, preferred services, contact numbers, and loyalty points.

### 6. Security, Two-Factor Authentication (2FA) & Audit Logs
- **Two-Factor Authentication (MFA / 2FA)**: Time-based One-Time Password (TOTP) compatible with Google Authenticator, Authy, and 1Password.
- **Rate Limiting**: Defends authentication endpoints against brute-force attacks with client & server-level backoff cooldowns.
- **Inactivity Timeout**: Automatic session expiration after 30 minutes of inactivity if "Remember Me" is unchecked.
- **Append-Only Audit Trail**: Immutable logging for all sensitive user events (`AUTH_LOGIN`, `SALE_RECORDED`, `REFUND_ISSUED`, `2FA_VERIFIED`, etc.) exportable in CSV and JSON formats.

---

## 💻 Tech Stack

### Frontend
- **Framework**: [React 18](https://react.dev/) + [Vite](https://vitejs.dev/)
- **Language**: [TypeScript 5](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS 3](https://tailwindcss.com/) + CSS variables
- **Icons**: [Lucide React](https://lucide.dev/)
- **Backend-as-a-Service**: [@supabase/supabase-js](https://supabase.com/docs/reference/javascript)

### Backend
- **Framework**: [FastAPI](https://fastapi.tiangolo.com/) (Python 3.10+)
- **Server**: [Uvicorn](https://www.uvicorn.org/)
- **Computer Vision**: [Ultralytics YOLOv8](https://docs.ultralytics.com/) (`models/best.pt`)
- **Image Processing**: OpenCV (`opencv-python`), NumPy

### Database & Cloud
- **Database**: PostgreSQL 15+ (hosted via Supabase)
- **Realtime**: Supabase Realtime Engine (Postgres Changes via WebSockets)
- **Object Storage**: Supabase Storage Buckets (`vehicle-captures` / `vehicles-images`)
- **Authentication**: Supabase Auth (GoTrue) with Bcrypt hashing & TOTP MFA

---

## 📁 Repository Structure

```
WashFlow/
├── FRONTEND/                      # React + Vite TypeScript Dashboard
│   ├── public/                    # Static assets, branding, and icons
│   ├── src/
│   │   ├── components/            # Modular UI components
│   │   │   ├── analytics/         # Financial & foot-traffic reconciliation
│   │   │   ├── auth/              # Login, register & password recovery
│   │   │   ├── cameras/           # Camera stream & hardware status
│   │   │   ├── common/            # Splash screen, loaders, toasts
│   │   │   ├── customers/         # Customer directory & history
│   │   │   ├── dashboard/         # KPI summaries & quick actions
│   │   │   ├── expenses/          # Expense ledger & categorization
│   │   │   ├── layout/            # TopNavbar, Sidebar & BottomNav
│   │   │   ├── modals/            # RecordSaleModal, ReceiptModal, etc.
│   │   │   ├── monitoring/        # Live Wash Floor & Bay grid
│   │   │   ├── pos/               # Cashier terminal interface
│   │   │   ├── services/          # Services management & pricing
│   │   │   └── settings/          # Security, 2FA, & Audit Logs
│   │   ├── context/               # AuthContext & WashFlowContext
│   │   ├── lib/                   # Supabase client, rate limiter, vehicle utils
│   │   ├── services/              # AuditLogService & VehicleDetectionService
│   │   ├── types/                 # TypeScript interfaces & domain types
│   │   ├── App.tsx                # Main view router & tab switcher
│   │   ├── index.css              # Global styles & Tailwind directives
│   │   └── main.tsx               # Application entry point
│   ├── .env.example               # Frontend environment template
│   ├── package.json
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── vite.config.ts
├── backend/                       # Python AI & Computer Vision Service
│   ├── app/
│   │   └── main.py                # FastAPI YOLO inference & upload endpoints
│   ├── models/
│   │   └── best.pt                # Custom-trained YOLOv8 vehicle classification weights
│   ├── .env.example               # Backend environment template
│   └── requirements.txt           # Python dependencies
├── docs/                          # Setup guides & technical specifications
│   └── esp32cam-supabase-setup.md # ESP32-CAM firmware & Supabase wiring guide
├── supabase_schema.sql            # Complete PostgreSQL schema, RLS policies, & indexes
└── README.md                      # Project documentation
```

---

## 🗄 Database Schema & Supabase Setup

The complete relational schema and security rules are provided in [`supabase_schema.sql`](file:///home/kieti/Projects/WashFlow/supabase_schema.sql).

### Key Tables

1. **`public.vehicle_captures`**:
   - Records raw camera detections (`image_path`, `captured_at`, `vehicle_class`).
   - Allowed vehicle classes: `car`, `truck`, `bus`, `motorcycle`.
2. **`public.vehicle_detections`**:
   - Live bay status tracker (`vehicle_class`, `image_url`, `confidence`, `bay_number`, `status`, `service`, `camera_id`, `plate_number`).
3. **`public.audit_logs`**:
   - Append-only security and operational audit trail (`action`, `category`, `details`, `user_id`, `user_email`, `timestamp`, `ip_address`).
   - Protected against modification (`UPDATE`/`DELETE` blocked).
4. **Storage Bucket `vehicle-captures` / `vehicles-images`**:
   - Stores vehicle photos uploaded from ESP32-CAM or dashboard.

---

## 🛠 Installation & Getting Started

### Prerequisites
- **Node.js** (v18.0.0 or later) & **npm**
- **Python** (v3.10 or later) & **pip**
- A **Supabase** account ([create free project](https://database.new))

---

### 1. Database Configuration (Supabase)

1. Open your project on [Supabase Dashboard](https://app.supabase.com).
2. Navigate to the **SQL Editor** tab.
3. Copy the contents of [`supabase_schema.sql`](file:///home/kieti/Projects/WashFlow/supabase_schema.sql) and execute the query.
4. Verify that:
   - Tables `vehicle_captures`, `vehicle_detections`, and `audit_logs` are created.
   - Storage bucket `vehicle-captures` is marked as **Public**.
   - Under **Database -> Publications**, `supabase_realtime` includes `vehicle_detections` and `audit_logs`.

---

### 2. Backend Setup (YOLOv8 + FastAPI)

```bash
# Navigate to the backend directory
cd backend

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install required packages
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env with your Supabase credentials

# Start the FastAPI inference server
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

The API will now be listening at `http://localhost:8000`. You can inspect interactive documentation at `http://localhost:8000/docs`.

---

### 3. Frontend Setup (React + Vite)

```bash
# Navigate to the frontend directory
cd FRONTEND

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
```

Open `.env` and set your Supabase API keys:
```ini
VITE_SUPABASE_URL=https://<your-project-id>.supabase.co
VITE_SUPABASE_ANON_KEY=<your-supabase-anon-key>
```

Start the Vite development server:
```bash
npm run dev
```

Visit `http://localhost:5173` in your browser.

To create an optimized production build:
```bash
npm run build
npm run preview
```

---

### 4. ESP32-CAM Hardware Configuration

For setting up the ESP32-CAM AI-Thinker module, camera wiring, Wi-Fi configuration, and direct Supabase REST image uploads, please consult the detailed guide:
👉 **[docs/esp32cam-supabase-setup.md](file:///home/kieti/Projects/WashFlow/docs/esp32cam-supabase-setup.md)**

---

## 🔐 Environment Variables Guide

### Frontend (`FRONTEND/.env`)
| Variable | Description | Example |
|---|---|---|
| `VITE_SUPABASE_URL` | Your Supabase Project HTTPS endpoint | `https://xyzproject.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | Public Anon / Client publishable key | `eyJhbGciOiJIUzI1NiIsInR5c...` |

### Backend (`backend/.env`)
| Variable | Description | Example |
|---|---|---|
| `SUPABASE_URL` | Supabase API URL | `https://xyzproject.supabase.co` |
| `SUPABASE_KEY` | Supabase Service Role Key or Anon Key | `eyJhbGciOiJIUzI1NiIsInR5c...` |
| `DATABASE_URL` | PostgreSQL Direct or Pooler Connection URI | `postgresql://postgres:...@...` |

---

## 📡 API Reference

### Backend Endpoints

#### 1. Root & Health Check
- **Endpoint**: `GET /`
- **Response**:
```json
{
  "status": "online",
  "service": "Vehicle Detection API",
  "model_classes": ["car", "truck", "bus", "motorcycle"]
}
```

#### 2. Run Vehicle Detection Inference
- **Endpoint**: `POST /detect`
- **Content-Type**: `multipart/form-data`
- **Body**: `file` (JPEG or PNG image file, max 10 MB)
- **Response**:
```json
{
  "success": true,
  "filename": "camera_capture_102.jpg",
  "timestamp": "2026-11-27T16:40:00Z",
  "image": {
    "width": 1280,
    "height": 720
  },
  "vehicle_count": 1,
  "detections": [
    {
      "class_id": 0,
      "class_name": "car",
      "confidence": 0.9654,
      "bbox": {
        "x1": 150.2,
        "y1": 80.5,
        "x2": 820.4,
        "y2": 610.1
      }
    }
  ]
}
```

---

## 🛡 Security & Rate Limiting

- **Password Encryption**: Handled via Supabase GoTrue Auth using bcrypt (cost factor 10). Passwords are never stored in plain text.
- **Two-Factor Authentication (2FA)**: Full TOTP implementation supporting assurance levels `aal1` (password authenticated) and `aal2` (MFA factor verified).
- **Brute Force Protection**: Multi-tiered rate limiter (`src/lib/rateLimiter.ts`):
  - Progressive backoff after failed login attempts.
  - Temporary lockouts after 5 consecutive failures.
  - Pre-auth security event logging into `public.audit_logs`.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) — see the codebase for full details.

Developed with ❤️ by **Sasira Automations / Mathias Kieti**.
