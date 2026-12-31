# Technical Architecture - Bilia Butcher Shop

## Overview
A microservices-inspired architecture using N-tier principles to separate concerns, improve maintainability, and ensure scalability.

## Tech Stack
- **Frontend**: React (Vite) + TypeScript + Tailwind CSS (Bilia Store & Admin Dashboard)
- **Backend**: Node.js (Express) + TypeScript
- **Database**: PostgreSQL 19
- **Containerization**: Docker & Docker Compose

## Architecture Decisions
- **Microservices-inspired**: Each service (Store, Admin, Server) is self-contained.
- **Authentication**: Centralized logic in the Server using bcrypt for password hashing and JWT for session management. Roles (Admin, Customer) are handled at the middleware level.
- **Linting**: Standardized ESLint & Prettier configurations enforced across all services.
- **Strict Mode**: TypeScript strict mode enabled project-wide.

## Deployment
Docker-based deployment ready for standard VPS hosting (e.g., Hostinger).
