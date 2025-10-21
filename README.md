
# SEOgaps — Web App Starter (Next.js + Tailwind)

**What this is:** a minimal, working web app scaffold that matches the Upwork spec at a high level:
- App Router (Next.js 14), Tailwind UI
- Multi-step form → /api/analyze (mock Claude call)
- Dashboard page (orders + generated articles — mocked)
- PayPal IPN route skeleton at /api/paypal/ipn
- Auth demo routes (login/logout) using cookies
- Ready for Vercel

## Run
npm install
npm run dev

## Deploy (Vercel)
- Push to GitHub
- Import on Vercel
- Add env (later): ANTHROPIC_API_KEY, PAYPAL_IPN_URL
- Connect real DB (Prisma + Postgres) when you’re ready

From here, wire real Claude calls, real IPN verification, and a DB.
