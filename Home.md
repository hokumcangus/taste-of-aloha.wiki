# 🌺 E Komo Mai to the Taste of Aloha Wiki

Welcome to the Taste of Aloha project!  
This wiki documents the structure of our monorepo so contributors can quickly understand how everything fits together.

## 📂 File Structure
```
taste-of-aloha/
  apps/
    web/                  # Vite.js frontend
      src/
        pages/            # React pages (Home, Menu, Checkout, etc.)
        routes/           # Client-side routing helpers
        components/       # UI components
        styles/           # Tailwind/Shadcn styles
      package.json
    backend/              # Node.js/Express or FastAPI backend
      src/
        index.js          # Entry point (server start)
        routes/           # API routes (menu, order, auth, etc.)
        controllers/      # Business logic
        models/           # Database models (Postgres, etc.)
        utils/            # Helpers (validation, middleware)
      package.json
    mobile/               # React - Wrap web page with React native wrapper (future)
  shared/
    configs/              # Shared configs (Docker, ESLint, Prettier)
    libs/                 # Shared utilities (schemas, constants)
  infra/
    docker-compose.yml    # Local dev orchestration
    k8s/                  # Kubernetes manifests (future scaling)
  tsconfig.app.json       # TypeScript config for apps
  tsconfig.base.json      # Base TypeScript config
  package.json            # Root-level dependencies (lint, prettier, husky)
  README.md