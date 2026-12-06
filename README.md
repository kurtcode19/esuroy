<div align="center">
  <img src="public/images/weblogo.png" alt="eSuroy Logo" width="120" />
  <h1>eSuroy — Smart Tourism Operating System</h1>
  <p><strong>Connecting Tourists, Local MSMEs, and Local Government Units (LGU) across Catarman, Camiguin Island</strong></p>

  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.8" />
    <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 6" />
    <img src="https://img.shields.io/badge/Firebase-Firestore_%26_Functions-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/Capacitor-8_Android-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" alt="Capacitor 8" />
    <img src="https://img.shields.io/badge/Gemini_AI-Trip_Planner-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini AI" />
  </p>
</div>

---

<p align="center">
  <img src="public/images/hero-sunken.png" alt="Camiguin Island — Sunken Cemetery" width="100%" />
</p>

## Overview

**eSuroy** is a unified, role-based **Smart Tourism OS** built for **Catarman, Camiguin, Philippines**. Designed for web, installable PWA, and Capacitor Android, eSuroy bridges three core stakeholders in one real-time platform:

1. **Tourists** — Discover island attractions, book verified accommodations, transport, and vehicle rentals with real-time room-level availability, generate an AI-powered itinerary, carry a QR **Digital Tourist Pass**, and trigger emergency SOS alerts.
2. **Local MSMEs (Businesses)** — Claim and manage listings, confirm bookings, track room/vehicle inventory, manage tours and reviews, monitor live revenue analytics, and receive automated payouts.
3. **Local Government Unit (LGU)** — Monitor real-time island visitor volume, scan Tourist Pass QR codes at port checkpoints (`checked_in` / `departed`), respond to live SOS safety incidents, oversee business verification, and manage settlements, disputes, and CSV reports.

---

## Project Highlights

| | |
| :--- | :--- |
| **Role** | Project Lead & Full-Stack Developer — Internix IT Solutions |
| **Category** | Civic Tech & Smart Tourism OS (Web · PWA · Capacitor Android) |
| **Core Stack** | React 19, TypeScript, Tailwind CSS 4, Firebase / Firestore, Gemini AI, Leaflet, Capacitor 8 |
| **Engineering Focus** | Multi-role Tourist, MSME & LGU portals shipped from one unified web/PWA/Android codebase |

- **Smart Tourist Experience**: Interactive Leaflet island map with marker clustering, room-level overlap-safe bookings, Gemini AI trip planner, and auto-provisioned QR Digital Tourist Passes.
- **Local MSME Operations**: Self-service business claiming, booking approval workflows, inventory management, review moderation, and Recharts revenue analytics.
- **LGU Port & Safety Command**: Live QR check-in/departure scanning at ports, GPS-tagged SOS incident tracking, business verification registry, and one-click CSV reports.

---

## Interface Showcase

<p align="center">
  <img src="docs/screenshots/01-home.png" alt="eSuroy Smart Tourism OS — Home Hero" width="100%" />
</p>

| Island Stays & Accommodations (`/stay`) | Gemini AI Trip Planner (`/planner`) |
| :---: | :---: |
| ![Island Stays](docs/screenshots/02-stay.png) | ![AI Trip Planner](docs/screenshots/03-planner.png) |

---

## Core Ecosystem & Highlights

### For Tourists
- **End-to-End Island Discovery & Booking**: Browse stays (`/stay`), transport (`/transport`), vehicle rentals (`/rentals`), and interactive Leaflet cluster maps (`/locations`).
- **Room-Level Availability & Overlap Protection**: Per-room date-range overlap detection (`capacityService`) with automated tax/total calculation and 48-hour refund eligibility checks.
- **AI Trip Planner (`/planner`)**: Powered by **Google Gemini** (`@google/genai`) with budget filtering, personalized day-by-day Camiguin itineraries, and saved trip persistence.
- **Digital QR Tourist Pass (`/pass`)**: Auto-provisioned `CTRM-P-YYYY-XXXX` pass for seamless port arrival/departure verification.
- **Mobile-First PWA & Android Shell (`/mobile`)**: Responsive bottom-tab mobile experience with offline-ready Workbox service worker and Capacitor 8 Android packaging.

### For Local MSMEs (`/business/*`)
- **Self-Service Business Onboarding (`/claim-business`)**: Directory-backed onboarding for accommodations, rentals, transport operators, and local shops.
- **Operations Console**: Real-time booking approval/rejection, room & vehicle inventory management, tour package editor, customer review moderation, and Recharts revenue analytics.
- **Integrated Payments & Payouts**: Cloud Functions scaffolding for Stripe Connect, PayMongo (GCash / Maya / GrabPay / Card), weekly automated payouts, and SaaS subscription tiers.

### For Catarman LGU (`/government/*`)
- **Port Operations & QR Check-In (`/check-in`)**: Live QR scanner (`html5-qrcode`) to verify Tourist Passes and log island arrivals and departures.
- **Safety & SOS Dispatch**: Real-time emergency incident tracking with GPS coordinates and broadcast alerts.
- **Registry, Settlements & Compliance**: MSME verification registry, dispute resolution workflows, audit trail logging, and one-click CSV data exports.

---

## System Architecture

```mermaid
flowchart LR
  subgraph Clients["Multi-Platform Clients"]
    Web["Web App (React 19 + Vite 6)"]
    PWA["Mobile PWA (Workbox)"]
    Android["Android APK (Capacitor 8)"]
  end

  subgraph Roles["Role-Based Experiences"]
    Tourist["Tourist Portal\nExplore · Book · AI Planner · QR Pass"]
    MSME["MSME Dashboard\nBookings · Inventory · Analytics"]
    LGU["LGU Command Center\nPort QR · Safety SOS · Settlements"]
  end

  subgraph Backend["Firebase & External Services"]
    Auth["Firebase Auth\n(Google & Native)"]
    FS["Cloud Firestore\n(Real-time onSnapshot)"]
    CF["Cloud Functions v2\nPayments · Payouts · Triggers"]
    AI["Google Gemini AI\nTrip Planner"]
    Pay["Stripe & PayMongo\nWebhooks & Connect"]
  end

  Clients --> Roles
  Roles --> Auth
  Roles --> FS
  Roles --> AI
  FS <--> CF
  CF <--> Pay
```

---

## Application Routes

| Route | View | Role / Access | Description |
| :--- | :--- | :---: | :--- |
| `/` | `LandingView` | Public | Island showcase, featured experiences, search widget, and booking process flow |
| `/stay` | `StayView` | Public | Accommodations directory with per-room date overlap & capacity validation |
| `/transport` | `TransportView` | Public | Ferries, multicabs, and island transfers |
| `/rentals` | `RentalsView` | Public | Scooters, motorcycles, SUVs, and bike rentals |
| `/locations` | `LocationsView` | Public | Interactive Leaflet map with marker clustering for Camiguin landmarks |
| `/planner` | `TripPlannerView` | Public | Gemini AI itinerary builder with budget preferences and saved trips |
| `/how-it-works` | `HowItWorksView` | Public | Step-by-step tourist onboarding guide |
| `/mobile` | `MobileAppView` | Public | Dedicated mobile shell (auto-routed on `<768px` viewports) |
| `/pass` | `TouristPassView` | Auth | Digital Tourist Pass with QR code & verification link |
| `/my-bookings` | `MyBookingsView` | Auth | Reservation history, QR tickets, and cancellation/refund requests |
| `/claim-business` | `ClaimBusinessView` | Auth | MSME registration and business directory claiming |
| `/business/*` | `BusinessDashboard` | `BUSINESS` | Analytics, bookings, inventory, rentals, tours, reviews, and settings |
| `/government/*` | `GovernmentDashboard` | `LGU` | Tourist registry, port QR check-in, safety/SOS, payments, settlements, reports |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript 5.8, Vite 6.2, Tailwind CSS 4, React Router 7, Motion (Framer Motion 12) |
| **Data & Maps** | Recharts, Leaflet, React-Leaflet, MarkerCluster |
| **QR & Media** | `qrcode.react`, `html5-qrcode`, `@duo-icons/react`, `sonner` |
| **Backend** | Firebase Auth, Cloud Firestore (`onSnapshot`), Firebase Cloud Functions v2 (Node.js 20) |
| **Payments** | Stripe (`stripe`, `@stripe/stripe-js`) & PayMongo Checkout / Webhooks |
| **AI** | Google Gemini (`@google/genai`) |
| **Mobile & PWA** | Capacitor 8 (Android), `vite-plugin-pwa`, Workbox |

---

## Visual Highlights

| Heritage & Landmarks | Island Mobility & Stays |
| :---: | :---: |
| ![Gui-ob Church Ruins](public/images/old-spanish-church-ruins-big-tree.jpg) | ![Tuasan Falls](public/images/tuasan.jpg) |
| **Sunken Cemetery & Old Church Ruins** | **Tuasan Falls & Nature Trails** |

---

## Project Structure

```text
esuroy/
├── src/
│   ├── components/
│   │   ├── business/       # MSME dashboard modules (Analytics, Bookings, Inventory, Tours, Rentals, Reviews)
│   │   ├── lgu/            # LGU modules (Registry, Port, Safety, Payments, Settlements, Reports)
│   │   ├── layout/         # Navigation, RoleNavigator, MobileHeader/BottomNav
│   │   ├── mobile/         # Mobile-first carousels, search, destination detail
│   │   └── shared/         # QRScanner, SOSButton, StripePaymentModal, ReviewForm, FancyLoader
│   ├── views/              # Top-level page views (Landing, Stay, Transport, Rentals, Planner, Dashboards)
│   ├── lib/                # Capacity, check-in, pass, refund, incident, review, audit & CSV services
│   ├── data/               # Curated Camiguin businesses, accommodations, rentals, transport & landmarks
│   └── context/            # Firebase AuthContext
├── functions/              # Firebase Cloud Functions v2 (Stripe, PayMongo, Payouts, Disputes, Triggers)
├── scripts/                # Firestore seed & demo cleanup utilities
├── android/                # Capacitor 8 Android native project
├── docs/                   # Architecture, business context & implementation documentation
└── firestore.rules         # Firestore role-based security rules
```

---

## Getting Started

### Prerequisites
- **Node.js 20+**
- A **Firebase project** with Authentication (Google Sign-In) and Cloud Firestore enabled

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your Firebase (and optional Stripe/Gemini) credentials:
```bash
cp .env.example .env
```

> **Note:** Never commit `.env` or real API keys to version control. For production deployments, proxy Gemini AI requests through authenticated Cloud Functions rather than exposing keys client-side.

### 3. Run Locally
```bash
npm run dev
```
The app runs at `http://localhost:3000`.

### 4. Type-Check & Production Build
```bash
npm run lint
npm run build
```

### 5. Cloud Functions (Optional)
```bash
cd functions
npm install
npm run build
```

### 6. Android (Capacitor)
```bash
npm run cap:build
npm run cap:open
```

---

## Documentation

- [System Summary](SYSTEM_SUMMARY.md) — Core entities, collections, auth flow, and business logic
- [Requirements Analysis](REQUIREMENTS_ANALYSIS.md) — Functional & stakeholder requirements
- [Implementation Roadmap](IMPLEMENTATION_ROADMAP.md) — Phased rollout milestones
- [Business Context](docs/BUSINESS_CONTEXT.md) — MSME & LGU ecosystem overview
