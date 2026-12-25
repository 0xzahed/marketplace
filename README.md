# Fixora

A home services marketplace prototype for Bangladesh. Customers find and book professionals, providers manage their work, and admins run the platform.

This is a front-end prototype. Login and payments are simulated, no real money moves, and data stays in the browser.

## Features

**Customers**
- Search and browse services, categories and providers
- Book a service with packages, a time slot and an address
- Dashboard for bookings, payments, messages, reviews and saved services

**Providers**
- Create and edit services
- Bookings, calendar, customers and earnings
- Portfolio and a verification flow

**Admins**
- Manage users, providers, services, categories and coupons
- Provider verification, disputes and reviews
- Payments and reports

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/marketplace.git
cd marketplace
npm install
npm run dev
```

Open http://localhost:3000. No environment variables are needed.

## Demo accounts

The login page has a one-click button for each role. No password is needed.

| Role | Email |
|---|---|
| Customer | `joy@example.com` |
| Provider | `rahim@fixora.demo` |
| Admin | `admin@fixora.demo` |

## Project structure

```text
src/app/          pages for customers, providers and admins
src/components/   shared interface components
src/data/         demo services, providers and categories
src/features/     mock authentication
src/lib/          pricing, permissions and formatting
src/store/        app state, saved in the browser
```

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zustand, React Hook Form, Zod and Recharts.
