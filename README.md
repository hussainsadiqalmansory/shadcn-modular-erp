# Shadcn Modular ERP & Admin Platform — Laravel 13, React 18, TypeScript & Inertia.js

![Shadcn Modular ERP Preview](public/images/shadcn-admin.png)

An enterprise-grade **Modular Business Management & ERP Platform** built with **Laravel 13**, **React 18**, **TypeScript**, **Inertia.js 3**, and **Shadcn UI (Tailwind CSS + Radix UI)**. Engineered using a clean Domain-Driven Modular Monorepo architecture (`Modules/`) with automated CI/CD pipelines.

---

## Key Architectural Highlights

- **Modern Shadcn UI & Radix Design System:**
  - Full Light / Dark / System mode support with persistent state.
  - Global Command Palette (`Cmd + K` / `Ctrl + K`) for instant navigation across modules.
  - Interactive analytics charts, data tables with server-side pagination/filtering, and accessible Radix primitives.
- **Domain-Driven Modular Architecture (`nwidart/laravel-modules`):**
  Each business domain is isolated in its own self-contained module (`Controllers`, `Models`, `Migrations`, `Policies`, and `React/TypeScript Pages`):

| Module | Domain Responsibility |
| :--- | :--- |
| **`Finance`** | Multi-account management, income/expense transactions, and budget tracking. |
| **`Invoice`** | End-to-end client billing, tax computation, status tracking, and PDF export (`DomPDF`). |
| **`Ecommerce`** | Product catalog, nested categories, inventory counts, and order processing. |
| **`Permission`** | Granular Role-Based Access Control (RBAC) powered by `spatie/laravel-permission`. |
| **`AiAdvisor`** | Intelligent financial and operational insights module. |
| **`Blog` & `Notification`** | Content publishing engine and real-time user alert broadcasting. |
| **`ModuleGenerator`** | Custom Artisan CLI scaffolding (`php artisan module:scaffold` & `php artisan site:generate`). |

- **Automated CI/CD Workflows (`.github/workflows/`):**
  - Automated PHPUnit testing, SQLite in-memory checks, and Vite asset compilation on every push.

---

## Tech Stack

- **Backend:** PHP 8.3+ · Laravel 13.x · Inertia.js 3.0 · Laravel Sanctum
- **Frontend:** React 18 · TypeScript · Shadcn UI · Tailwind CSS · Tabler Icons · Vite
- **Packages:** `nwidart/laravel-modules`, `spatie/laravel-permission`, `owen-it/laravel-auditing`, `brick/money`, `barryvdh/laravel-dompdf`

---

## Quick Start & Local Installation

    git clone https://github.com/hussainsadiqalmansory/shadcn-modular-erp.git
    cd shadcn-modular-erp
    composer install
    npm install
    cp .env.example .env
    php artisan key:generate
    php artisan migrate --seed
    composer run dev

---

## Developed By
**Eng. Hussain Al-Mansory** — [@hussainsadiqalmansory](https://github.com/hussainsadiqalmansory)
