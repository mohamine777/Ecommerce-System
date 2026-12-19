# LUXE STORE

### A Luxury E-Commerce Experience

A full-stack luxury e-commerce platform featuring a modern navy-and-gold design, a customer storefront, and a comprehensive admin dashboard.

**React · TypeScript · Express · PostgreSQL · Drizzle ORM**

---

## Overview

**Luxe Store** is a full-stack e-commerce application designed to deliver a premium online shopping experience.

Built as a **pnpm monorepo**, the project combines a React storefront, an Express REST API, and a PostgreSQL database managed with Drizzle ORM.

The application follows a contract-first API architecture using OpenAPI, Orval, and Zod to maintain consistency between backend endpoints and frontend data fetching.

## Features

### Customer Storefront

- Modern landing page with hero section and featured products.
- Product catalog with search, filtering, and sorting.
- Product details with image gallery, reviews, and ratings.
- Shopping cart and wishlist management.
- Order placement and order history.
- Coupon code validation during checkout.
- Customer profile management.
- Avatar upload and password changes.
- User registration and login with JWT authentication.
- Dark and light theme support.

### Admin Dashboard

- Analytics dashboard with statistics and revenue charts.
- Product management (CRUD).
- Category management (CRUD).
- User management.
- Order management.
- Coupon management.
- Product image uploads.
- In-app notifications for new orders.

### Payment System

> **Important:** Payments are simulated. The `POST /api/payment/card` endpoint validates card fields and returns a simulated success response. No real payment gateway is integrated. Do not submit real payment card information.

---

## Screenshots

The repository includes a social preview image:

![Luxe Store Preview](artifacts/luxe-store/public/opengraph.jpg)

You can add additional screenshots here to showcase the storefront, product pages, shopping cart, and admin dashboard.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Monorepo | pnpm Workspaces |
| Language | TypeScript 5.9 |
| Frontend | React 19, Vite 7, Wouter |
| Styling | Tailwind CSS 4 |
| UI Components | shadcn/ui, Radix UI |
| Data Fetching | TanStack Query |
| Charts | Recharts |
| Animations | Framer Motion |
| Backend | Node.js, Express 5 |
| Database | PostgreSQL |
| ORM | Drizzle ORM |
| Authentication | JWT, HMAC-SHA256, bcryptjs |
| API Documentation | OpenAPI 3 |
| Code Generation | Orval, Zod |
| Logging | Pino |
| File Uploads | Multer |

---

## Project Structure

```text
.
├── artifacts/
│   ├── api-server/
│   │   └── src/
│   │       ├── routes/
│   │       ├── middlewares/
│   │       └── lib/
│   │
│   ├── luxe-store/
│   │   └── src/
│   │       ├── pages/
│   │       ├── components/
│   │       └── hooks/
│   │
│   └── mockup-sandbox/
│
├── lib/
│   ├── api-spec/
│   ├── api-client-react/
│   ├── api-zod/
│   └── db/
│       └── src/
│           └── schema/
│
├── scripts/
├── pnpm-workspace.yaml
└── package.json
```

---

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js 22.12 or later.
- pnpm 10.x.
- PostgreSQL 14 or later.

**Note:** This project uses pnpm workspaces and blocks npm and Yarn through its preinstall configuration.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

cd YOUR_REPOSITORY
```

Replace the repository URL with your actual GitHub repository URL.

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Create the Database

Create a PostgreSQL database named `luxe_store`.

```bash
createdb luxe_store
```

Alternatively, execute this SQL command:

```sql
CREATE DATABASE luxe_store;
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory of the project.

```env
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/luxe_store

PORT=8080

JWT_SECRET=your_long_random_secret
```

#### Environment Variables

| Variable | Required | Description |
|---|---|---|
| DATABASE_URL | Yes | PostgreSQL connection string |
| PORT | Yes | API server port |
| JWT_SECRET | Yes | JWT signing secret |
| LOG_LEVEL | No | Logging level (default: info) |
| API_PORT | No | API proxy target (default: 8080) |
| VITE_PORT | No | Frontend development port (default: 21248) |
| BASE_PATH | No | Frontend base path (default: /) |

**Security:** Always configure a strong JWT secret. The current source code contains an insecure fallback if the environment variable is missing.

Never commit your `.env` file or expose your credentials.

### 5. Create Database Tables

Run:

```bash
pnpm --filter @workspace/db run push
```

This applies the Drizzle database schema.

### 6. Install Seed Dependencies

The database seed script requires `bcryptjs` and `tsx`.

Install them once:

```bash
pnpm --filter @workspace/db add -D bcryptjs tsx
```

### 7. Seed the Database

Run:

```bash
pnpm --filter @workspace/db exec tsx seed.ts
```

The seed script creates demo data, including:

- 2 demo users.
- 5 categories.
- 13 products.
- 3 coupon codes.

#### Demo Accounts

| Role | Email | Password |
|---|---|---|
| Admin | admin@luxe.com | admin123 |
| Customer | customer@luxe.com | customer123 |

#### Demo Coupons

| Coupon Code | Discount |
|---|---|
| LUXE10 | 10% |
| LUXE20 | 20% |
| WELCOME | 15% |

**Important:** These credentials are intended for local development only. Change them before any public deployment.

### 8. Run the Application

Open two terminals from the project root.

**Terminal 1 — Backend API**

```bash
pnpm --filter @workspace/api-server run dev
```

Backend URL:

```text
http://localhost:8080
```

**Terminal 2 — Frontend**

```bash
pnpm --filter @workspace/luxe-store run dev
```

Frontend URL:

```text
http://localhost:21248
```

Open your browser and visit:

**http://localhost:21248**

The backend development command builds the API with esbuild before starting it. It does not automatically reload backend changes.

---

## Available Scripts

Run these commands from the project root.

| Command | Description |
|---|---|
| `pnpm install` | Install dependencies |
| `pnpm run typecheck` | Type-check the project |
| `pnpm run typecheck:libs` | Type-check library packages |
| `pnpm run build` | Type-check and build packages |
| `pnpm --filter @workspace/api-spec run codegen` | Generate API hooks and Zod schemas |
| `pnpm --filter @workspace/db run push` | Apply database schema |
| `pnpm --filter @workspace/db run push-force` | Apply schema without confirmation |
| `pnpm --filter @workspace/api-server run dev` | Start backend |
| `pnpm --filter @workspace/luxe-store run dev` | Start frontend |
| `pnpm --filter @workspace/luxe-store run build` | Build frontend for production |
| `pnpm --filter @workspace/luxe-store run serve` | Preview production frontend |

---

## API Overview

All API endpoints use the `/api` prefix.

Protected endpoints require JWT authentication:

```http
Authorization: Bearer YOUR_TOKEN
```

The complete API specification is available at:

[`lib/api-spec/openapi.yaml`](lib/api-spec/openapi.yaml)

### Main API Modules

| Module | Endpoints |
|---|---|
| Health | `GET /api/healthz` |
| Authentication | `/api/auth/*` |
| Profile | `/api/profile`, `/api/user/profile` |
| Products | `/api/products/*` |
| Categories | `/api/categories/*` |
| Cart | `/api/cart/*` |
| Orders | `/api/orders/*` |
| Reviews | `/api/reviews/*` |
| Wishlist | `/api/wishlist/*` |
| Coupons | `/api/coupons/*` |
| Notifications | `/api/notifications/*` |
| Payment | `/api/payment/card` |
| Admin | `/api/admin/*` |

Admin endpoints require an authenticated user with the `admin` role.

---

## Database Structure

The application uses PostgreSQL with Drizzle ORM.

Main database tables:

- `users`
- `categories`
- `products`
- `cart`
- `orders`
- `order_items`
- `reviews`
- `wishlist`
- `coupons`
- `notifications`

Database schemas are maintained in:

```text
lib/db/src/schema/
```

---

## Development Architecture

### Contract-First API

The project uses OpenAPI as the single source of truth for its API contract.

The development workflow is:

1. Update the OpenAPI specification.
2. Run the Orval code-generation command.
3. Generate React Query hooks and Zod schemas.
4. Use the generated client in the frontend.

Generated files should not be edited manually.

### Important Development Notes

- Generated React Query hooks already include the `/api` prefix.
- Drizzle numeric columns may return values as strings.
- Express 5 requires compatible wildcard route syntax.
- Uploaded files are stored in the API server's uploads directory.
- Authentication tokens are stored in browser localStorage using `luxe_token` and `luxe_user`.

---

## Security Considerations

Before using this project in production, consider the following:

- Configure a strong, unique `JWT_SECRET`.
- Remove or change demo account credentials.
- Replace simulated payments with a trusted payment provider.
- Configure CORS with an explicit origin allowlist.
- Validate uploaded file types and sizes.
- Add rate limiting and appropriate security headers.
- Protect sensitive environment variables.
- Review authentication and authorization policies.

This project is a development and portfolio starting point, not a production-certified payment platform.

---

## Deployment

The repository includes Replit configuration files.

For other hosting providers, build the frontend:

```bash
pnpm --filter @workspace/luxe-store run build
```

Frontend production output:

```text
artifacts/luxe-store/dist/public
```

Build the API:

```bash
pnpm --filter @workspace/api-server run build
```

Backend production bundle:

```text
artifacts/api-server/dist/index.mjs
```

For deployment:

1. Configure PostgreSQL.
2. Set production environment variables.
3. Build the frontend and backend.
4. Serve frontend static files with SPA fallback.
5. Run the API behind a reverse proxy.
6. Forward `/api` and `/uploads` requests to the API server.
7. Apply production security configurations.

Deployment commands and settings may vary depending on your hosting provider.

---

## License

The root package configuration declares the project license as MIT. Include an MIT `LICENSE` file in the repository to make the license terms explicit.

---

<div align="center">

**LUXE STORE**

*Elevating the Online Shopping Experience.*

Built with React, TypeScript, Express, and PostgreSQL.

</div>
