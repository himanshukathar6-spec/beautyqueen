# BeautyQueen — Next.js starter

A responsive BeautyQueen storefront starter built with Next.js App Router, React, TypeScript and Tailwind CSS v4.

## Run locally

1. Install Node.js 20.9+.
2. In this folder run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.

## Included
- Responsive BeautyQueen homepage, shop and service catalog
- Product search/category filtering
- Persistent browser cart (localStorage), quantity updates and subtotal
- Demo checkout form
- Appointment request form with service/date/time selection
- Account sign-in placeholder
- Admin dashboard preview

## Before production
This is a functional frontend MVP scaffold, not a live commerce backend. Product/service data is currently local demo data. Before launch:
- Connect PostgreSQL + Prisma and move catalog, inventory, orders, customers and appointment slots to the database.
- Add Auth.js authentication and role-based authorization. Protect `/admin` on the server.
- Integrate Razorpay using server-created orders and verified payment webhooks. Never trust client-side payment status.
- Implement server-side inventory reservation, shipping/tax rules, order confirmation emails/SMS and cancellation/refund flows.
- Add real appointment availability, timezone handling, booking conflict prevention and staff/location capacity.
- Replace demo images/content and configure image hosting.
- Add validation, rate limiting, privacy/consent, security headers, logging, tests and monitoring.

## Design note
The supplied Figma Site URL exposed its page title but not its visual layers/assets to the build environment. This starter uses a warm ivory/rose editorial beauty aesthetic as a first pass. Share screenshots or a PDF export to match the reference pixel-for-pixel.
