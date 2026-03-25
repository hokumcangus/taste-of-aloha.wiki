# 🧪 Testing Strategy & Guide

This guide covers the full testing suite for the **Taste of Aloha** application, including Backend API tests and Frontend component tests.

## 🛠️ The Tech Stack
- **Backend**: [Jest](https://jestjs.io/) + [Supertest](https://github.com/visionmedia/supertest) for API testing.
- **Frontend**: [Vitest](https://vitest.dev/) + [React Testing Library](https://testing-library.com/react) for component testing.

---

## 🚀 Running Tests

### From the Root Directory
```bash
# Run everything once
npm run test

# Run both suites with coverage reports
npm run test:coverage

Scope | Command | Description
-- | -- | --
Backend | npm --workspace apps/backend run test | Standard Jest run
Backend | npm --workspace apps/backend run test:watch | Re-runs on save
Frontend | npm --workspace apps/web run test | Standard Vitest run
Frontend | npm --workspace apps/web run test:ui | Interactive Vitest UI
