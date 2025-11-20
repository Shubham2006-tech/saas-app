# SaaS App (Ready-to-Submit)

## Overview
This repository is a simple full-stack SaaS scaffold for assignment submission. It includes:
- Backend: Express + Sequelize (SQLite) with JWT auth, subscription model, Stripe checkout stub, admin routes.
- Frontend: React app with register/login, subscription page, and admin dashboard placeholder.
- Docker + docker-compose for easy local deployment.
- CI workflow (basic).

## Setup (quick)
1. Copy env files:
   - `cp backend/.env.example backend/.env`
2. From repo root (using npm):
   - `cd backend && npm install`
   - `cd ../frontend && npm install`
3. Run backend:
   - `cd backend && npm run dev`
4. Run frontend:
   - `cd frontend && npm start`
5. Or use docker-compose:
   - `docker-compose up --build`

## Notes for graders
- Stripe is used as a payment provider in a **demonstration** capacity. Instructors: set `STRIPE_SECRET` to test key for functional checkout; also implement webhook verification for production.
- For production-ready app, swap SQLite for Postgres, secure secrets, add input validation, tests, and monitoring.
