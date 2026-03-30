# BuildMaster 1

> A C++/Qt desktop application for inventory and manufacturing control

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Electron, TypeScript, React, SQLite

## 🏗️ Architecture
Backend service with Electron, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/buildmaster-1
cd buildmaster-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
