# E-Commerce Marketplace API

Marketplace backend (eBay-style) built with Node.js, Express, PostgreSQL, Prisma, and Redis.

**Author:** Frank Gyebi  
**Status:** Scaffolded (schema + project foundation). Core implementation pending.

## Planned features

- Customer/seller/admin accounts with JWT auth
- Product listings, categories, search/filtering
- Cart, wishlist, checkout, orders, shipping
- Stripe sandbox payments + webhook verification
- Refunds, reviews/ratings, seller dashboards
- Inventory concurrency control, idempotency keys
- Redis caching, background email notifications

## What's included now

- Project structure (`src/modules/*`, middleware, config, routes, jobs, tests)
- Prisma schema covering users/sellers/products/categories/cart/orders/payments/refunds/reviews/wishlist/addresses
- Dockerfile + docker-compose (API + Postgres + Redis)
- `.env.example`

## Next implementation phases

1. Config/middleware/auth (same standards as Project 1)
2. Products/categories/search
3. Cart/wishlist/checkout with transactions + inventory checks
4. Orders/payments/webhooks/idempotency
5. Reviews/seller dashboard/admin
6. Tests + Swagger + README completion

## Setup (once implemented)

```bash
cp .env.example .env
npm install
npm run prisma:generate
npm run prisma:migrate
npm run dev
```
