# Bilia Butcher Shop (بيلية - بوتشر شوب) 🥩

A modern, full-stack e-commerce solution for a butcher shop, featuring a customer store, an administrative dashboard, and a robust back-end with AI integration.

## 🚀 Project Overview

This project is built with a microservices-inspired architecture, containerized with Docker for easy deployment and scalability.

- **Store (Bilia)**: Customer-facing React application named 'Bilia' (بيلية).
- **Admin**: Internal management dashboard for products and orders.
- **Server**: Node.js Express API handling business logic and database interactions.
- **Database**: PostgreSQL 19 for reliable data storage.

## 🛠 Tech Stack

- **Frontend**: React (Vite) + TypeScript + Tailwind CSS
- **Backend**: Node.js (Express) + TypeScript
- **Database**: PostgreSQL 19
- **Containerization**: Docker & Docker Compose
- **Linting**: ESLint + Prettier

## 📁 Directory Structure

```text
butcher-shop/
├── store/          # React + Vite (Customer Store)
├── admin/          # React + Vite (Admin Dashboard)
├── server/         # Express + TypeScript (API)
├── docker-compose.yml
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) and Docker Compose installed.

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/bahaasalimsalama/butcher-shop.git
   cd butcher-shop
   ```

2. **Run with Docker Compose:**
   ```bash
   docker-compose up --build
   ```

### Accessing the Services

- **Store**: [http://localhost:5173](http://localhost:5173)
- **Admin**: [http://localhost:5174](http://localhost:5174)
- **Server API**: [http://localhost:5000](http://localhost:5000)
- **Database**: `localhost:5432`

## 🏗 Planned Features

- [ ] AI Mechanic/Butcher assistant integration.
- [ ] 3D product visualization.
- [ ] Real-time order tracking.
- [ ] Industrial Dark theme design.

## 📄 License

This project is open-source and public.
