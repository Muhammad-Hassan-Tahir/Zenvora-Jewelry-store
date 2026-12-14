
# Zenvora — Full-Stack MERN Jewelry Ecommerce Platform

A deploy-ready React + Node.js + Express + MongoDB ecommerce application for **Zenvora Jewelry**, featuring JWT authentication, atomic inventory checkout, customer email confirmation (registration verification, order confirmation, and order status notifications via Nodemailer), and an Admin Studio with live email logs.

## Architecture
```text
zenvora-ecommerce/
├── client/                  # React 18 + Vite storefront & admin studio
│   ├── src/
│   │   ├── features/
│   │   │   ├── admin/       # Dashboard, product editor, categories, orders, customers, email logs
│   │   │   ├── catalog/     # ProductCard & ProductGrid
│   │   │   └── store/       # Header, footer, shop, category, product, cart, checkout, account, verify-email
│   │   ├── shared/          # API client, ToastContext, StoreContext, Field/Heading/Banner, currency/storage
│   │   └── styles/          # Global responsive luxury stylesheet
├── server/                  # Node.js + Express + Mongoose API
│   ├── src/
│   │   ├── config/          # Env loader & MongoDB connection
│   │   ├── middleware/      # JWT auth, role guards, centralized error handler
│   │   ├── models/          # User, Category, Product, Order, EmailLog
│   │   ├── routes/          # auth, products, categories, orders, admin
│   │   ├── seed/            # Idempotent categories, jewelry products, and admin account
│   │   └── services/        # Nodemailer email module & luxury HTML email templates
│   └── tests/               # Node test suite
├── Dockerfile               # Multi-stage production container
├── render.yaml              # Render single-service deployment blueprint
└── .env.example             # Environment configuration template
```

## Key Features
- **MongoDB + Mongoose Persistence**: Products, categories/subcategories, customer accounts, wishlists, orders, and sent email logs.
- **JWT + bcrypt Authentication**: Secure password hashing, role-based access control (`customer` / `admin`), profile updates, and protected checkout.
- **Email Confirmation Module (Nodemailer)**:
  - **Account Confirmation Email**: Sent on customer registration with a 6-digit code and clickable `/verify-email?token=...` link.
  - **Order Confirmation Email**: Branded HTML receipt with itemized pricing, shipping details, and order number sent automatically on checkout.
  - **Order Status Email**: Sent automatically when an admin updates an order status (`Confirmed`, `Processing`, `Shipped`, `Delivered`, `Cancelled`).
  - **Zero-config Dev Preview Mode**: If `SMTP_HOST` is omitted, emails are logged to MongoDB (`EmailLog`) and viewable in **Admin → Email Logs → View HTML** without crashing.
- **Atomic Stock Control**: Checkout reserves product stock atomically and rolls back on insufficient inventory; cancelling an order restores stock.

## Local Setup
1. **Configure environment variables**:
   ```bash
   cp .env.example .env
   ```
   Set `MONGODB_URI` to your local MongoDB (`mongodb://127.0.0.1:27017/zenvora`) or MongoDB Atlas connection string.
   Optionally configure `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, and `EMAIL_FROM` for live email delivery.

2. **Install dependencies**:
   ```bash
   npm run install:all
   ```

3. **Run development servers** (Vite on `http://localhost:5173`, Express API on `http://localhost:5000`):
   ```bash
   npm run dev
   ```

4. **Run production build & start**:
   ```bash
   npm run build
   npm start
   ```

5. **Run tests**:
   ```bash
   npm test
   ```

## Default Admin Seed (Development)
On first startup with an empty database, the server seeds categories, 8 curated jewelry pieces, and an admin user from `.env` (`ADMIN_EMAIL` / `ADMIN_PASSWORD`, defaulting in development to `admin@zenvora.demo` / `Admin123!`). **Change `ADMIN_PASSWORD` and `JWT_SECRET` before deploying publicly.**

## Production Deployment
- **Single-service Node (Render / Railway / VPS)**: Run `npm run build` then `npm start`. Express serves both `/api/*` and the built `client/dist` SPA.
- **Docker**:
  ```bash
  docker build -t zenvora-store .
  docker run -p 5000:5000 --env-file .env zenvora-store
  ```
=======
# Zenvora-Jewelry-store
ZENVORA is a full-stack e-commerce web application featuring a modern shopping experience, secure user authentication, product management, shopping cart, wishlist, order processing, and an admin dashboard. Built with modern web technologies, focusing on scalability, performance, and responsive design. Full-Stack E-Commerce Web Application

