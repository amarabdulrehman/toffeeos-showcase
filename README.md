# ToffeeOS

**Restaurant software that cafés run their day on:** point of sale, kitchen display, tables, menu, stock, recipes and delivery, in one multi-tenant app. Built and run by [Krimsols](https://amarabdurrehman.me).

**Used at two cafés · 5,000+ real orders · 333 Playwright end-to-end tests + 228 Vitest unit tests before every release**

> The source code is private because ToffeeOS is a commercial product with live customers. This page explains what it does and how it's built. I'm happy to walk through the code in an interview.

**Website:** [toffeeos.com](https://toffeeos.com) · **Case study:** [amarabdurrehman.me](https://amarabdurrehman.me)

[![toffeeos.com: the till that keeps selling when the internet stops](docs/toffeeos-site.jpg)](https://toffeeos.com)

---

## What it does

**At the counter**
- Dine-in, takeaway and delivery orders, with sizes, add-ons and notes on each line
- Waiter orders that the counter approves, plus a live order queue and alerts
- Discounts, voids, service charge, rounding, and tax by payment method
- Split payments, refunds, editing a paid bill, complimentary items, and a cash drawer
- Receipts and kitchen tickets printed at the till
- Cash orders keep working when the internet drops, and sync when it's back, with a review screen for any conflicts

**In the kitchen**
- Kitchen display: tickets arrive live, get marked ready, and can be recalled

**In the back office**
- Floors and tables with live status
- Menu with categories, sizes, add-on groups, per-branch prices, and spreadsheet import
- Stock: ingredients, storerooms, goods received, suppliers, purchase orders, transfers and adjustments
- Recipes that take stock out as dishes sell, with dish cost and margin
- Delivery orders with rider assignment
- Sales and item-wise reports
- Several restaurants on one install, each with its own branches, staff and permissions, and each restaurant's data kept apart from the others

## How it's built

| Layer | Choice |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript |
| Data | PostgreSQL on Supabase, Prisma 7 |
| Auth | Auth.js v5: email and password, staff PIN, phone OTP |
| Realtime | Supabase Realtime, for the kitchen display and order queue |
| UI | Tailwind CSS, shadcn/ui |
| Quality | 333 Playwright end-to-end tests, 228 Vitest tests, Sentry |
| Hosting | Vercel |

## How it's kept honest

- **Tests drive the real browser.** The end-to-end suite walks through orders, payments, the cash drawer, branch switching, permissions and accessibility before anything ships.
- **Every feature claim is checked against the code.** A written inventory records, for each feature, whether it is live, partial or not built, and points to the file that does it.
- **Public claims are tested.** A test fails if the website promises something the app doesn't do.

---

<sub>Built by [Amar Abdur Rehman](https://github.com/amarabdulrehman) · Islamabad, Pakistan</sub>
