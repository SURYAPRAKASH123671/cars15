# Cars 15 | Car Inventory and Finance Demo

A full-stack portfolio application for browsing a seeded car catalogue, comparing listings, and trying booking and finance flows. The web client uses Next.js/React and TypeScript; the API is a separate Spring Boot service.

**Frontend preview:** [cars15.vercel.app](https://cars15.vercel.app/)

> The public URL is a frontend demo. When the backend is unavailable, the interface uses local demo state for login and selected workflows. This does not represent a deployed or production backend. The complete API and MySQL stack can be run locally.

## Features

- Search, filter, sort, and compare vehicle listings.
- Wishlist and recently viewed items stored in browser local storage.
- Vehicle detail pages, test-drive booking, price alerts, and finance calculations.
- Spring Boot REST endpoints for cars, authentication, bookings, wishlists, alerts, and administration.
- MySQL persistence with an H2 local default, JWT, BCrypt, and role checks.

The inventory and activity counts are seeded demonstration data, not real dealer inventory or business metrics.

## Architecture

```text
Next.js / React client -> Spring Boot REST API -> Spring Data JPA -> MySQL
          |                      |
          +-> local demo state   +-> JWT / role checks
```

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, React, TypeScript, Tailwind CSS |
| Backend | Java 17, Spring Boot 3, Spring MVC, Spring Security |
| Data | MySQL, H2, Spring Data JPA |
| Testing | Spring Boot Test, MockMvc |
| Delivery | Docker, Docker Compose, GitHub Actions, Vercel frontend preview |

## Run locally

### Frontend only

```powershell
npm ci
npm run dev
```

Open `http://localhost:3000`. The frontend can use local demo state when the API cannot be reached.

### Backend with H2

```powershell
cd backend
mvn spring-boot:run
```

The backend defaults to an in-memory H2 database. Set a `JWT_SECRET` through the environment for local API testing. The H2 console is available at `/h2-console` in local development only.

### Full stack with Docker Compose

```powershell
Copy-Item .env.example .env
# Edit .env and replace local-only values.
docker compose up --build
```

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8080`
- MySQL: `localhost:3307`

The values in `.env.example` are for isolated local use. Never reuse them in a shared or public environment. The seeded login data is also local demo data; do not expose it as production credentials.

## Verification

```powershell
npm ci
npm run build
mvn -f backend/pom.xml test
```

GitHub Actions builds the frontend and runs the backend test suite.

## API examples

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Register a buyer account |
| `POST` | `/api/auth/login` | Authenticate and receive a JWT |
| `GET` | `/api/cars` | Browse seeded inventory |
| `GET` | `/api/cars/{id}` | Read a listing |
| `POST` | `/api/bookings` | Request a test drive |
| `GET` | `/api/bookings/me` | Read the authenticated user's bookings |
| `POST` | `/api/alerts` | Create a price alert |

## Troubleshooting

- If port `3000`, `8080`, or `3307` is occupied, stop the conflicting process or adjust the matching Compose port mapping.
- If Docker reports missing variables, copy `.env.example` to `.env` and set the local values.
- If a login or booking falls back to demo behavior in the public frontend, the API is unavailable; run the backend or full Compose stack to inspect the API path.
- Keep the H2 console enabled only for local development.

## Project structure

```text
app/          Next.js pages and route handlers
backend/      Spring Boot API, persistence, security, and tests
components/   Reusable React interface components
data/         Seeded frontend demo data
lib/          API client and local demo storage
types/        TypeScript data types
```
