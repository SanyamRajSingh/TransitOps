# TransitOps – Smart Transport & Fleet Operations Platform

[![OSDHack 2026 Submission](https://img.shields.io/badge/Submission-OSDHack%202026-blue.svg?style=for-the-badge)](https://github.com/SanyamRajSingh/TransitOps)
[![Build Status](https://img.shields.io/badge/Build-Passing-emerald.svg?style=for-the-badge)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg?style=for-the-badge)]()

**TransitOps** is an enterprise-grade, highly responsive web application engineered to modernize and streamline end-to-end fleet and logistics management. Built with performance, accessibility, and offline-readiness in mind, TransitOps provides logistics operators with intuitive real-time tracking, comprehensive lifecycle management for vehicles and drivers, intelligent expense categorization, and deep operational analytics.

---

## 📖 Brief Description

Managing modern logistics requires continuous real-time oversight over vehicles, drivers, maintenance schedules, fuel consumption, and financial expenditures. Traditional transport management systems suffer from high latency, cumbersome interfaces, and strict dependence on cloud connectivity. 

**TransitOps** solves these challenges by combining an ultra-fast, modern frontend built with React 18 and TypeScript with an intelligent **offline-first, on-device edge architecture**. Operators can manage dispatch workflows, monitor vehicle health, assign drivers, and analyze cost breakdowns with zero perceived latency, whether connected to a enterprise REST API or operating autonomously on the edge.

---

## ✨ Features

- **🚀 Global Command Palette (`Ctrl+K` / `Cmd+K`)**: Instantaneous fuzzy-search across vehicles, drivers, active trips, and system settings for lightning-fast keyboard-first navigation.
- **📍 Comprehensive Fleet & Vehicle Lifecycle**: Track registration details, odometer readings, service statuses (`Active`, `Maintenance`, `Out of Service`), and assign specific drivers to vehicles.
- **🧑‍✈️ Driver & Dispatch Management**: Maintain detailed driver profiles, license verification, safety ratings, and availability status (`On Duty`, `Off Duty`, `On Trip`).
- **🛣️ Dynamic Trip Scheduling & Timeline**: Schedule, dispatch, and track trips from origin to destination with complete lifecycle states (`Draft`, `Scheduled`, `In Progress`, `Completed`, `Cancelled`).
- **🔧 Preventive Maintenance Logging**: Log service requests, track actual vs. estimated repair costs (in **₹ INR**), monitor parts usage, and assign mechanics to prevent fleet downtime.
- **⛽ Fuel & Expense Categorization**: Log refueling records and categorize operational expenses (`Fuel`, `Tolls`, `Repairs`, `Insurance`, `Compliance`) with automated multi-status workflows (`Pending`, `Approved`, `Rejected`).
- **📊 Deep Operational Analytics**: Interactive, real-time KPI dashboards and multi-dimensional Recharts visualization covering cost breakdowns, mileage efficiency, and maintenance trends.
- **🔔 Non-Blocking Global Toast System**: Immediate, accessible feedback for all data mutations, warnings, and system events.
- **🌓 Adaptive UI & Accessibility**: Built using Radix UI primitives with smooth animations, custom scrollbars, and full keyboard/screen-reader accessibility across mobile, tablet, and desktop devices.
- **💾 Offline-First State Persistence**: Automatic, zero-latency local data synchronization that guarantees continuous operation and data retention even without network access.

---

## 🛠️ Tech Stack

### **Frontend & Core Engine**
- **Core Framework**: React 18, TypeScript, Vite
- **State Management & Data Fetching**: TanStack React Query (`@tanstack/react-query`), Custom Reactive Hooks, Context API
- **Routing**: React Router v6 (Lazy-loaded route splitting with React Suspense)
- **Styling & Design System**: Tailwind CSS v4, Class Variance Authority (`cva`), `clsx`, `tailwind-merge`
- **UI Components & Icons**: Radix UI Accessible Primitives, Lucide React Icons
- **Forms & Validation**: React Hook Form, Zod Strict Schema Validation
- **Data Visualization**: Recharts, GSAP Animations

### **Backend Infrastructure (Included API Layer)**
- **Runtime & Architecture**: Node.js, Express.js REST API
- **ORM & Database**: Prisma ORM, PostgreSQL Schema & Migrations
- **Security & Authentication**: JSON Web Tokens (JWT), Bcrypt password hashing, Role-Based Access Control (RBAC) middleware

---

## ⚡ Installation Instructions

Follow these steps to set up and run TransitOps locally on your machine:

### **Prerequisites**
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher (or yarn / pnpm)

### **1. Clone the Repository**
```bash
git clone https://github.com/SanyamRajSingh/TransitOps.git
cd TransitOps
```

### **2. Install Dependencies**
Install all required packages for the frontend application:
```bash
npm install
```

*(Optional) If exploring the backend API layer, install server dependencies:*
```bash
cd server && npm install && cd ..
```

---

## 💻 Usage Instructions

### **Running the Application Locally**
Start the high-speed Vite development server:
```bash
npm run dev
```
Open your browser and navigate to **`http://localhost:5173`**. The application will automatically initialize with rich, internally consistent Indian logistics demo data.

### **Production Build & Verification**
To verify type safety and generate optimized production bundles:
```bash
npm run build
```
To preview the compiled production build locally:
```bash
npm run preview
```

### **Keyboard Shortcuts & Quick Navigation**
- Press **`Ctrl + K`** (or **`Cmd + K`** on macOS) from any screen to launch the intelligent Command Palette.
- Type any vehicle plate number, driver name, or page title to jump instantly without touching the mouse.

---

## 🧠 How the project uses On Device AI

TransitOps is engineered to execute high-speed data calculations and intelligent decision workflows locally inside the user's browser, strictly adhering to an **On-Device / Edge Processing Architecture**:

1. **Local Fuzzy Matching & Query Intelligence**: The global Command Palette (`Ctrl+K`) computes multi-attribute fuzzy search scoring across thousands of vehicle records, driver histories, and trip manifests entirely on the client thread without making server calls.
2. **Edge-Based Data Validation & Transformation**: All user inputs, financial calculations, date-time transformations, and entity relation constraints are validated instantaneously on-device using Zod schemas and reactive TypeScript evaluation pipelines.
3. **Autonomous Local State Engine (`mockStorage`)**: Rather than relying on cloud-bound data round-trips that introduce network latency and downtime risks, TransitOps utilizes an on-device persistence layer (`src/lib/mockStorage.ts`) that synchronizes domain entities across window event streams in real time.
4. **Zero-Latency Client-Side Analytics**: Complex financial aggregations, fuel efficiency ratios, and multi-variable operational KPIs are dynamically computed on-device in real time to power instant data visualizations and alerts without external compute dependencies.

---

## 🎥 Demo Video Link

> **[Watch TransitOps E2E Demo Video on Google Drive](https://drive.google.com/file/d/19bhfdLq8zEjT7EpYQ959T5hg1q2664oa/view?usp=sharing)**

---

## 📸 Screenshots & Core Modules

| Dashboard & KPI Overview | Fleet & Electric Vehicle Management |
| :---: | :---: |
| ![Dashboard & KPI Overview](docs/screenshots/dashboard.png) | ![Fleet & Electric Vehicle Management](docs/screenshots/fleet.png) |
| *Real-time metrics for active trips, utilization, maintenance status, and monthly fuel cost overview.* | *Comprehensive registry tracking Sedans, Vans, and Electric Semi-trucks (BMW i4, eSprinter, Tesla Semi, XCIENT).* |

| Trip Dispatch & Multi-attribute Filtering | Maintenance & Service Scheduling |
| :---: | :---: |
| ![Trip Dispatch & Multi-attribute Filtering](docs/screenshots/trips.png) | ![Maintenance & Service Scheduling](docs/screenshots/maintenance.png) |
| *Full route management with dynamic origin/destination search, schedule status, and cargo tracking.* | *Automated tracking for upcoming, pending, in-progress, and overdue vehicle diagnostic services.* |

| Financial Analytics & Fuel Consumption | Driver License & Status Management |
| :---: | :---: |
| ![Financial Analytics & Fuel Consumption](docs/screenshots/analytics.png) | ![Driver License & Status Management](docs/screenshots/drivers.png) |
| *Interactive weekly trip volume, distance curves, and monthly fuel spend vs. consumption bar charts.* | *Driver assignment tracking, contact info, status monitoring (On Trip, Available, On Leave), and license expiration dates.* |

---

## 👥 Contributors

- **Sanyam Raj Singh** – *Project Lead & Full Stack Engineer* ([@SanyamRajSingh](https://github.com/SanyamRajSingh))
- **Isha Chakravorty** – *Core Developer & Frontend/UI Specialist* ([@Isha-Chakravorty](https://github.com/Isha-Chakravorty))
- **Praneet** – *Core Developer & Operations Workflow Engineer* ([@Praneet6](https://github.com/Praneet6))
- **Hersita** – *Core Developer & Data/Analytics Integration Engineer* ([@hersita-01](https://github.com/hersita-01))

---

## 🏁 Conclusion

TransitOps demonstrates how modern web technologies can transform traditional logistics management into a sleek, real-time, and highly reliable operational experience. By combining an accessible, responsive UI with robust on-device data processing and a clean enterprise architecture, TransitOps provides fleet operators with the exact tools needed to reduce costs, eliminate downtime, and optimize transport operations at scale.


