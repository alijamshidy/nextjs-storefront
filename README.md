# Next.js storefront

A full-stack online store built with Next.js 16, Prisma, PostgreSQL, Clerk, Stripe, and Cloudinary. Shoppers browse products, save favorites, review items, and pay with Stripe Embedded Checkout. One admin account manages the catalog and views orders and sales.

Live demo: [next-js-fullstack-storefront.vercel.app](https://next-js-fullstack-storefront.vercel.app)

## Features

- Product catalog with debounced search by name or company and a grid or list layout
- Product pages with ratings, reviews, and a share button
- Cart stored per signed-in user in PostgreSQL
- Favorites list
- Checkout with Stripe Embedded Checkout and an order history table
- Admin area to create, edit, and delete products, and to view orders and sales
- Clerk sign-in and sign-up through modal components
- Light and dark themes

## Tech stack

- [Next.js 16](https://nextjs.org/) (App Router), [React 18](https://react.dev/), and [TypeScript](https://www.typescriptlang.org/)
- [Prisma 7](https://www.prisma.io/) with PostgreSQL through the `@prisma/adapter-pg` driver adapter
- [Clerk](https://clerk.com/) for authentication
- [Stripe](https://stripe.com/) for payments
- [Cloudinary](https://cloudinary.com/) for product images
- [Tailwind CSS 4](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), and shadcn-style components
- [Zod](https://zod.dev/) for form validation

## Getting started

### Prerequisites

- Node.js 20.9 or later
- A PostgreSQL database
- A [Clerk](https://clerk.com/) application
- A [Stripe](https://stripe.com/) account (test keys work)
- A [Cloudinary](https://cloudinary.com/) account

### Run locally

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/alijamshidy/nextjs-storefront.git
   cd nextjs-storefront
   npm install
   ```

2. Create the environment file and fill in your values:

   ```bash
   cp .env.example .env
   ```

   Name the file `.env`. `prisma.config.ts` loads it with `dotenv/config`, which does not read `.env.local`.

3. Create the database schema and seed the demo products:

   ```bash
   npx prisma db push
   npx prisma db seed
   ```

   The repository has no migrations, so `db push` creates the tables straight from `prisma/schema.prisma`. The seed script inserts the products in `prisma/products.json`.

4. Start the development server:

   ```bash
   npm run dev
   ```

The app runs at `http://localhost:3000`.

To make yourself the admin, sign in once, copy your Clerk user ID from the Clerk dashboard, and set it as `ADMIN_USER_ID`.

## Environment variables

[`.env.example`](.env.example) lists every variable.

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_SECRET_KEY` | Clerk secret key |
| `ADMIN_USER_ID` | Clerk user ID that can open `/admin` |
| `STRIPE_SECRET_KEY` | Stripe secret key used to create checkout sessions |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe publishable key |
| `CLOUDINARY_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET` | Cloudinary credentials |
| `NEXT_PUBLIC_WEBSITE_URL` | Public site URL used by the share button |
| `KEEP_ALIVE_TOKEN` | Token that `GET /api/keep-alive` requires |

## How it works

### Access control

`proxy.ts` is the Next.js 16 replacement for `middleware.ts`. Visitors can open `/`, `/products`, and `/about` without signing in. Every other route requires a Clerk session. Only the user whose ID equals `ADMIN_USER_ID` can open `/admin`, and other users go back to `/`.

### Data access

Pages read and write data through server actions in `utils/actions.ts`, backed by the Prisma client in `utils/db.ts`. The schema defines `Product`, `Favorite`, `Review`, `Cart`, `CartItem`, and `Order`. Users exist only as Clerk IDs in a `clerkId` column.

### Checkout flow

1. The cart page runs `createOrderAction`, which replaces any unpaid order of the user with a new `Order` and redirects to `/checkout?orderId=…&cartId=…`.
2. The checkout page asks `POST /api/payment` for a Stripe Checkout session and renders Stripe's embedded checkout form.
3. After payment, Stripe redirects to `GET /api/confirm?session_id=…`. That route retrieves the session, marks the order as paid, deletes the cart, and redirects to `/orders`.

The flow confirms payment through this redirect and does not use Stripe webhooks.

### API routes

| Route | Access | Description |
| --- | --- | --- |
| `POST /api/payment` | Signed-in users | Creates the Stripe Checkout session for a cart |
| `GET /api/confirm` | Signed-in users | Confirms the Stripe session and marks the order as paid |
| `GET /api/keep-alive` | Requires `?token=` | Runs a minimal query so a hosted database stays awake. Without the token it returns `403` |

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Generate the Prisma client and build for production |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## Project structure

```text
app/           routes: catalog, cart, checkout, favorites, orders, reviews, admin, API
components/    feature components and ui primitives
prisma/        schema, seed script, and demo products
utils/         server actions, Prisma client, validation schemas, Cloudinary helpers
proxy.ts       Clerk route protection and the admin gate
```
