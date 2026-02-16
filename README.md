# 🪙 SpendWise: Full-Stack Finance Tracker

SpendWise is a high-performance personal finance and subscription management platform. Built with a focus on End-to-End Type Safety, the project demonstrates a professional-grade architecture using a modern "Grandstack" (Prisma, GraphQL, React).

## 🚀 Technical Stack

- Frontend: React 19 (Vite) + TypeScript + Tailwind CSS 4.
- State Management: Zustand for global UI/Auth state + Apollo Client for server-state caching.
- Backend: Node.js + Apollo Server (GraphQL).
- Database & ORM: PostgreSQL + Prisma 7.
- Infrastructure: Docker Compose orchestrating Nginx (Reverse Proxy), Backend, Frontend, and DB.

## 🛠 Key Architectural Features

### 🔐 Advanced Security

- Dual-Token Authentication: Implementation of short-lived Access JWTs (stored in memory) and long-lived Refresh JWTs (stored in httpOnly cookies).
- Session Revocation: Refresh tokens are tracked in the database via Prisma, allowing for remote logout and session management.
- Password Hashing: Utilizing Argon2 with unique per-user salts to prevent rainbow table attacks.

### 🏗 Type-Safe Ecosystem

- Single Source of Truth: Database schema changes in schema.prisma propagate through the system.
- GraphQL CodeGen: Automatic generation of TypeScript hooks and interfaces based on the GraphQL schema, ensuring frontend-backend synchronization.

### 🐳 DevOps & DX

- Reverse Proxy: Nginx handles request routing, eliminating CORS issues and unifying the API/Frontend under a single port.
- Hot Reload: Fully containerized development environment with instant feedback for both frontend (Vite HMR) and backend (ts-node-dev).

## 📂 Project Structure

Plaintext

├── backend/            # Apollo Server, Prisma logic, and Auth middleware
├── frontend/           # React application, Zustand stores, and Tailwind styles
├── nginx/              # Reverse proxy configuration
├── docker-compose.yml  # System orchestration
└── .env.example        # Template for environment variables

## 🚦 Getting Started

### Prerequisites

- Docker & Docker Compose
- Node.js (for local linting/IDE support)

### Setup

Clone the repository:

```Bash
git clone https://github.com/alexlead/spendwise_fullstack_project.git
cd spendwise_fullstack_project
```

Configure environment variables:

```Bash
cp .env.example .env
```

Launch the stack:

```Bash
docker-compose up --build
```

Initialize the database:

```Bash
docker-compose exec backend npx prisma migrate dev
```

The application will be available at http://localhost