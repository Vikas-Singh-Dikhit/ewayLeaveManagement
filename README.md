# ewayLeaveManagement

> **Modern Enterprise Leave Management Web Application** built with **React 18**, **TypeScript**, **Vite**, **shadcn/ui**, **TanStack Query**, and **PWA** support.

---

## Overview

`ewayLeaveManagement` is a responsive leave-management portal supporting employee leave requests, multi-level approvals, HR administration, leave policy & holiday management, balance adjustments, audit logging, and reporting.

---

## Key Features

- **Employee Self-Service:** Apply for leave (`ApplyLeave`), view leave balances (`LeaveBalanceCards`), and track request statuses (`MyLeaves`).
- **Manager & HR Approvals:** Dedicated approval queue (`Approvals`) with interactive `ApprovalDialog` and `LeaveRequestCard` components.
- **HR Administration:** Manage employees (`EmployeeManagement`), leave policies (`LeavePolicyManagement`), holidays (`HolidayManagement`), and balance adjustments (`LeaveAdjustments`).
- **Governance & Analytics:** Audit log viewer (`AuditLogs`), reporting (`Reports`), and dashboard KPIs (`Dashboard`).
- **Progressive Web App (PWA):** Offline-ready manifest and service worker bundling via `vite-plugin-pwa`.

---

## Architecture

```mermaid
flowchart LR
    User["Employee / Manager / HR"] --> App["React 18 + Vite SPA"]
    App --> Contexts["AuthContext / LeaveContext / HRContext"]
    App --> Query["TanStack React Query"]
    App --> Pages["Dashboard / ApplyLeave / Approvals / HR Admin / Reports"]
    App --> PWA["vite-plugin-pwa Service Worker"]
```

---

## Technology Stack

- **Frontend:** React 18, TypeScript 5.8, Vite 5 (SWC), React Router DOM 6
- **UI Components:** shadcn/ui (Radix UI primitives), Tailwind CSS 3, Lucide Icons, Recharts
- **Forms & Validation:** React Hook Form, Zod, `@hookform/resolvers`
- **State & Caching:** TanStack React Query 5, React Contexts (`AuthContext`, `LeaveContext`, `HRContext`)
- **PWA:** `vite-plugin-pwa`, Workbox

---

## Project Structure

```text
src/
├── components/
│   ├── common/          # PageHeader, StatsCard
│   ├── layout/          # AppLayout, Sidebar
│   ├── leave/           # ApprovalDialog, LeaveApplicationForm, LeaveBalanceCards, LeaveRequestCard
│   └── ui/              # shadcn/ui primitives
├── contexts/            # AuthContext, LeaveContext, HRContext
├── pages/               # Login, Dashboard, ApplyLeave, MyLeaves, Approvals, HR & Reports
└── App.tsx              # Application routes & providers
```

---

## Installation & Running Locally

```bash
npm install
npm run dev
```

### Build & Lint

```bash
npm run build      # Production Vite bundle
npm run lint       # ESLint check
npm run preview    # Preview production build
```

---

## Security Considerations

- Store any backend API endpoints or keys in `.env` files (never commit `.env` to Git).
- See [SECURITY.md](SECURITY.md) for reporting guidelines.
