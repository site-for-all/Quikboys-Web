# Quikboys-Web

This file provides guidance to Claude Code when working with this repository.

---

## Quikboys Ecosystem — Shared Context

> This section is shared across all Quikboys repos. Any dev using Claude Code gets this context automatically.

### All Repositories

| Repo | Purpose | Frontend | Backend | Deploy |
|------|---------|----------|---------|--------|
| **QuikBoys** | NestJS monolith — orders, drivers, vendors, payments | — | NestJS + Prisma | ECS Fargate |
| **Quikboys-AdminPanel** | Admin dashboard + FastAPI backend | Next.js | FastAPI + SQLAlchemy | Amplify + ECS |
| **Quikboys-VendorPortal** | Vendor-facing portal (basePath `/partner`) | Next.js | Uses AdminPanel FastAPI | Amplify |
| **Quikboys-VMS** | Vendor Management System (admin side) | Next.js | Uses AdminPanel FastAPI | Amplify |
| **Quikboys-PWA** | Customer-facing Progressive Web App | Next.js | Uses NestJS backend | Amplify |
| **QuikBoys-DeliveryApp** | Driver/delivery agent mobile app | React Native (Expo) | Uses NestJS backend | EAS Build |
| **Quikboys-Web** | Marketing/landing website | Next.js | — | Amplify |

### Shared Database Architecture

- **Single RDS PostgreSQL** shared by NestJS (Prisma) and FastAPI (SQLAlchemy)
- NestJS backend: `QuikBoys/backend/delivery-app-backend` — Prisma ORM
- FastAPI backend: `Quikboys-AdminPanel/backend` — SQLAlchemy + Alembic
- **Prisma is the single source of truth for shared table schemas**

### CRITICAL: Dual-ORM Schema Change Rule

When making ANY database schema change (columns, constraints, indexes):

1. **ALWAYS update BOTH ORMs:**
   - Prisma schema: `QuikBoys/backend/delivery-app-backend/prisma/schema.prisma`
   - Alembic migration: `Quikboys-AdminPanel/backend/alembic/versions/`
2. **NEVER use ALTER TABLE** in FastAPI's `database.py` for shared tables
3. **Check constraints match** between both ORMs before deploying
4. Prisma migrations can silently recreate constraints that Alembic dropped (and vice versa)

### Shared Tech Stack
- Frontend: Next.js + shadcn/ui (new-york) + Zustand + Tailwind CSS 4
- Auth: JWT (vendor portal), Google OAuth (admin), phone OTP (customer/driver)
- Infra: AWS Amplify (frontends) + ECS Fargate (backends) + S3 (uploads)
- CI/CD: GitHub Actions for ECS, Amplify auto-builds on push
