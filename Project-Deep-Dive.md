# 📚 Taste of Aloha: Project Deep Dive & Learning Guide

> This document is the consolidated knowledge base for the project history, architecture, and learning resources.

## 🎓 Learning Journey
This project was built to demonstrate a full-stack monorepo. Key concepts explored:
- **Monorepo Architecture**: Managing `apps/web` and `apps/backend` in one place.
- **Database**: Prisma ORM with PostgreSQL.
- **State Management**: Handling a Shopping Cart from API to UI.

## 🛠 Advanced Architecture
### Backend Flow
The backend uses Express.js. Data flows from:
`Prisma Schema` -> `Database Seed` -> `API Routes` -> `Frontend Hook`

### Database Setup (Historical Context)
Originally, we had separate models for "Snacks" and "Menu." We consolidated these into a single `MenuItem` table with a `category` field to simplify the queries.

## 🧪 Testing Philosophy
We use `npm run test` across the workspace. 
- **Unit Tests**: Check individual logic.
- **Coverage**: Aim for 80%+ on core shopping cart logic.

---
*Note: For the latest setup commands, refer back to the [README.md] in the main repository.*