# ts-event-bus-1

> TS Event Bus 1: TypeScript event bus and pub/sub system for microservices

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
TypeScript, Node.js, Express, PostgreSQL, Prisma

## 🏗️ Architecture
Three-tier architecture: TypeScript, Node.js backend, React/TypeScript frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/ts-event-bus-1
cd ts-event-bus-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
