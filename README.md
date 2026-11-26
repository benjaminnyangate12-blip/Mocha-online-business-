# Mocha Online Business (MOB)

Responsive React + Vite marketplace starter for buyers, sellers and advertisers.

## What is included

- Responsive marketplace homepage
- Product search and category filters
- Shopping cart and quantity controls
- Seller listing form
- Supabase email/password authentication wiring
- Supabase product listing integration
- SQL schema with starter Row Level Security policies
- Checkout and advertising preview screens

## Important status

This is a working **starter/MVP interface**, not a live transactional marketplace yet.
The cart is currently browser-session state. Checkout only displays a notice; it does not charge money.
Do not accept real payments until server-side order creation, payment verification/webhooks,
refund handling, seller payout rules, and security policies have been implemented and tested.

## Run on a computer

1. Install Node.js (LTS) from https://nodejs.org/
2. Extract this project folder.
3. Open a terminal in the project folder.
4. Run `npm install`
5. Run `npm run dev`
6. Open the local URL shown by Vite (usually http://localhost:5173).

## Connect Supabase

1. Create a project at https://supabase.com/dashboard
2. Open SQL Editor and run `supabase/schema.sql`.
3. Open Project Settings / API (or Connect) and copy the Project URL and anon/publishable key.
4. Copy `.env.example` to `.env.local`.
5. Fill in:
   - `VITE_SUPABASE_URL=your-project-url`
   - `VITE_SUPABASE_ANON_KEY=your-publishable-or-anon-key`
6. Restart the dev server.

Never put a Supabase service-role key, payment secret, or card credentials in a `VITE_` variable.
Those secrets belong only on a trusted server.

## Deploy to Vercel

1. Push this folder to a new GitHub repository named `mocha-online-business`.
2. In Vercel choose Add New > Project and import that repository.
3. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
4. Add the two Supabase environment variables in Vercel Project Settings > Environment Variables.
5. Deploy.

## Payments roadmap

Pesapal is a candidate gateway for Kenya because it supports mobile money and card methods.
Before going live:
1. Open a Pesapal business/merchant account and complete its onboarding.
2. Obtain sandbox credentials and follow the current official API documentation.
3. Implement payment initiation in a server-side API/Edge Function.
4. Verify payment status server-side using the provider's API/webhook; never trust a browser redirect alone.
5. Create an order record before payment, mark it paid only after verified confirmation,
   and implement idempotency, refunds, reconciliation and seller payouts.
6. Test sandbox flows before requesting live activation.

Official resources:
- https://www.pesapal.com/business/online/api-plugins
- https://www.pesapal.com/business/faqs
- https://supabase.com/docs/guides/auth/quickstarts/react
- https://vercel.com/docs

## Before production

- Add robust buyer/seller/admin role management (admin role must never be self-assignable).
- Add product image uploads to Supabase Storage with file validation.
- Add orders, order_items, payments, ad_campaigns and seller_payouts tables.
- Write and test RLS policies for every table.
- Add stock management, delivery, cancellation, returns and dispute workflows.
- Add terms, privacy policy, seller rules and customer support.
