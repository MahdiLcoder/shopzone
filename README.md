# ShopZone

**A cross-platform e-commerce app for Android and iOS, built with Flutter and PostgreSQL.**

Created by **Mehdi Abidi** · [GitHub repository](https://github.com/MahdiLcoder/shopzone)

ShopZone combines a Flutter mobile storefront with a Node.js/Express REST API. The app supports browsing products, managing a cart and addresses, checkout, order tracking, and reviews.

## Features

- Browse and search products, view categories and product details, and see ratings and stock.
- Register and sign in; protected API routes use JWT authentication and bcrypt password hashing.
- Add and update cart items, manage delivery addresses, and place orders.
- View order history and status tracking; checkout validates stock and updates orders transactionally.
- Accept payments through Stripe PaymentIntents.
- Provide product, order, customer, and statistics endpoints for store administration.
- Upload product images and customer avatars through the API.
- Switch between light and dark themes in the mobile app.

The `admin-dashboard/` directory contains a lightweight static dashboard. It expects the API at `http://localhost:3000/api`; some dashboard actions are placeholders.

## Technology

| Area | Technologies |
| --- | --- |
| Mobile app | Flutter, Dart, Provider |
| API | Node.js, Express |
| Database | PostgreSQL, `pg` |
| Authentication | JWT, `bcryptjs` |
| Payments | Stripe |

## Project layout

```text
admin-dashboard/   Static admin dashboard
backend/           Express API, middleware, and route handlers
lib/               Flutter app, screens, providers, and services
sql/               Database schema, migration, and sample data
test/              Flutter tests
```

## Run locally

### Requirements

- Flutter SDK compatible with Dart `>=3.1.0 <4.0.0`
- Node.js 18 or later and npm
- PostgreSQL
- Stripe test credentials to use payment endpoints

### 1. Create and initialize the database

From the repository root, create a PostgreSQL database and run the schema, migration, and sample data scripts in order:

```bash
createdb shopzone
psql -d shopzone -f sql/schema.sql
psql -d shopzone -f sql/migration_v2.sql
psql -d shopzone -f sql/seed.sql
```

The schema creates the core store tables. The migration adds fields and tables for payments, tracking, notifications, and administration.

### 2. Configure and start the API

Create `backend/.env` locally (do not commit it) with your PostgreSQL connection details and a strong JWT secret:

```dotenv
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=shopzone
DB_USER=postgres
DB_PASSWORD=replace_with_your_database_password
JWT_SECRET=replace_with_a_long_random_secret
STRIPE_SECRET_KEY=sk_test_replace_with_your_stripe_test_key
# Needed only for validating Stripe webhooks:
STRIPE_WEBHOOK_SECRET=whsec_replace_with_your_webhook_signing_secret
```

Then install dependencies and start the development server:

```bash
cd backend
npm install
npm run dev
```

The API listens on port `3000` by default. Check that it is running with:

```bash
curl http://localhost:3000/api/health
```

### 3. Start the Flutter app

In a second terminal, from the repository root:

```bash
flutter pub get
flutter run
```

Before running the app, update `baseUrl` in [`lib/utils/constants.dart`](lib/utils/constants.dart) to point to your API:

| Target | Example API URL |
| --- | --- |
| Android emulator | `http://10.0.2.2:3000/api` |
| iOS simulator | `http://localhost:3000/api` |
| Physical device | `http://<your-computer-lan-ip>:3000/api` |

The physical device and development computer must be on the same network. Use HTTPS for deployments.

### Admin dashboard

Open `admin-dashboard/index.html` in a browser. For a non-local API, update the `API` constant in that file. The dashboard requires an account with the admin role; some create/edit/detail actions are not implemented yet.

## API overview

The API is mounted under `/api`. User- and admin-specific routes require a bearer token unless noted.

| Prefix | Purpose |
| --- | --- |
| `/auth` | Registration and login |
| `/products` | Product catalog and categories |
| `/cart`, `/addresses` | Customer cart and saved addresses |
| `/orders`, `/payments`, `/tracking` | Checkout, payment, order history, and tracking |
| `/reviews` | Product reviews and helpful votes |
| `/admin` | Store statistics, products, orders, and customers |
| `/upload` | Product images and customer avatars |
| `/notifications` | Device-token registration |

## Configuration and secrets

- Keep `backend/.env` and service-account credentials private.
- Firebase mobile config files are intentionally ignored by Git. They are not required by the app's current Flutter setup; download them locally only when enabling Firebase on mobile.
- Server-side Firebase notifications are optional and require `FIREBASE_SERVICE_ACCOUNT` to contain service-account JSON.
