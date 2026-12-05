# DaySpot — Upgraded Calendar & Events App

Note: this repository is named `our-cyonwo-calender` (the name is spelled that way in the repository); the app inside it is DaySpot, upgraded from the static 2026 calendar site.

A Next.js 14 + React 18 calendar and events app backed by Supabase, with USA events automation via Ticketmaster and Eventbrite (see `SETUP.md`). Package name: `dayspot-upgraded` v2.0.0.

## Setup

Full setup is in [SETUP.md](SETUP.md). In short:

```bash
npm install
cp .env.example .env.local
# Fill in .env.local with your Supabase URL and keys, Ticketmaster API key,
# Eventbrite API key, and a cron secret (see SETUP.md)
npm run dev
```

Then open http://localhost:3000. You need Node.js 18+, plus free accounts for Supabase, Ticketmaster Developer, Eventbrite, and Vercel for deployment.

## License

MIT — see [LICENSE](LICENSE).
