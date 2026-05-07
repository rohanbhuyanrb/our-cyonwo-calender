# DaySpot – Upgraded Platform Setup Guide
## Full USA Events Automation with Ticketmaster, Eventbrite, Supabase & Vercel Cron

---

## 📋 Prerequisites

- Node.js 18+
- A [Vercel](https://vercel.com) account (free tier works)
- A [Supabase](https://supabase.com) account (free tier works)
- A [Ticketmaster Developer](https://developer.ticketmaster.com/) account (free)
- An [Eventbrite](https://www.eventbrite.com/platform/api) account (free)

---

## 🗄️ Step 1: Set Up Supabase

1. Go to [app.supabase.com](https://app.supabase.com) → **New Project**
2. Choose a name (e.g. `dayspot`) and a strong database password
3. Select region closest to your users (e.g. `us-east-1`)
4. Wait ~2 minutes for the project to provision

### Run the Database Migration

1. In Supabase, go to **SQL Editor** → **New Query**
2. Open the file `supabase/migrations/001_initial_schema.sql`
3. Paste the entire contents and click **Run**
4. You should see: `Success. No rows returned`

### Get Your Supabase Keys

Go to **Project Settings** → **API**:
- Copy `Project URL` → this is `NEXT_PUBLIC_SUPABASE_URL`
- Copy `anon public` key → this is `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- Copy `service_role` key → this is `SUPABASE_SERVICE_ROLE_KEY`

---

## 🎟️ Step 2: Get Ticketmaster API Key

1. Go to [developer.ticketmaster.com](https://developer.ticketmaster.com/)
2. Click **Sign In** → **Register**
3. Go to **My Apps** → **Create New App**
4. Copy your **Consumer Key** → this is `TICKETMASTER_API_KEY`
5. Free tier allows 5,000 API calls/day — plenty for our cron jobs

---

## 🎪 Step 3: Get Eventbrite API Key

1. Go to [eventbrite.com/platform/api](https://www.eventbrite.com/platform/api)
2. Log in → **API Keys** → **Create API Key**
3. Copy your **Private Token** → this is `EVENTBRITE_API_KEY`

---

## 🔑 Step 4: Generate Cron Secret

Run this in your terminal to generate a secure random secret:
```bash
openssl rand -hex 32
```
Save this as `CRON_SECRET`.

---

## 💻 Step 5: Local Development Setup

```bash
# Clone / navigate to the project
cd dayspot-upgraded

# Install dependencies
npm install

# Copy env file
cp .env.example .env.local

# Fill in your .env.local values:
# NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
# NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
# SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...
# TICKETMASTER_API_KEY=your-key
# EVENTBRITE_API_KEY=your-key
# CRON_SECRET=your-generated-secret
# NEXT_PUBLIC_APP_URL=http://localhost:3000

# Run development server
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000)

### Manually Trigger Event Fetch (Local Test)
```bash
# Fetch events (replace YOUR_SECRET with your CRON_SECRET)
curl -H "Authorization: Bearer YOUR_SECRET" http://localhost:3000/api/cron/fetch-events

# Fetch trending
curl -H "Authorization: Bearer YOUR_SECRET" http://localhost:3000/api/cron/fetch-trending

# Cleanup expired
curl -H "Authorization: Bearer YOUR_SECRET" http://localhost:3000/api/cron/cleanup-events
```

---

## 🚀 Step 6: Deploy to Vercel

### Option A: Vercel CLI
```bash
npm install -g vercel
vercel login
vercel --prod
```

### Option B: GitHub Integration
1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repository
4. Click **Deploy**

### Add Environment Variables in Vercel

In your Vercel project → **Settings** → **Environment Variables**, add:

| Variable | Value |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Your Supabase service role key |
| `TICKETMASTER_API_KEY` | Your Ticketmaster API key |
| `EVENTBRITE_API_KEY` | Your Eventbrite private token |
| `CRON_SECRET` | Your generated secret |
| `NEXT_PUBLIC_APP_URL` | `https://your-app.vercel.app` |

> ⚠️ **Important**: `SUPABASE_SERVICE_ROLE_KEY` should NOT have `NEXT_PUBLIC_` prefix — it's server-only.

### Verify Cron Jobs

After deploying:
1. Go to Vercel → **Settings** → **Cron Jobs**
2. You should see 3 cron jobs:
   - `/api/cron/fetch-events` — every 6 hours
   - `/api/cron/fetch-trending` — every 6 hours
   - `/api/cron/cleanup-events` — daily at midnight

3. Click **Run Now** on `fetch-events` to populate the database immediately

---

## 🔄 Step 7: First Data Population

After deploying, manually trigger the cron jobs once to populate your database:

```bash
# Replace YOUR_DOMAIN and YOUR_SECRET
curl -H "Authorization: Bearer YOUR_SECRET" https://YOUR_DOMAIN/api/cron/fetch-events
curl -H "Authorization: Bearer YOUR_SECRET" https://YOUR_DOMAIN/api/cron/fetch-trending
```

Or use the Vercel dashboard → Cron Jobs → Run Now.

---

## 📁 Project Structure

```
dayspot-upgraded/
├── app/
│   ├── api/
│   │   ├── events/route.ts          # GET /api/events (with filters)
│   │   ├── trending/route.ts        # GET /api/trending
│   │   ├── search/route.ts          # GET /api/search?q=...
│   │   └── cron/
│   │       ├── fetch-events/        # Cron: fetch from TM + EB
│   │       ├── fetch-trending/      # Cron: fetch Google Trends
│   │       └── cleanup-events/      # Cron: remove expired events
│   ├── events/
│   │   └── [state]/page.tsx         # /events/california, /events/texas, etc.
│   ├── globals.css                  # All styles (DaySpot original + new)
│   ├── layout.tsx                   # Root layout with metadata
│   ├── page.tsx                     # Homepage
│   ├── not-found.tsx                # 404 page
│   ├── sitemap.ts                   # Auto sitemap for all 50 states
│   └── robots.ts                    # robots.txt
├── components/
│   ├── ui/
│   │   ├── EventCard.tsx            # Reusable event card (3 sizes)
│   │   └── Navbar.tsx               # Sticky navbar
│   ├── sections/
│   │   ├── HeroSection.tsx          # Hero with live search
│   │   ├── TrendingSection.tsx      # 🔥 Trending events
│   │   ├── UpcomingSection.tsx      # This week / 15 days / month tabs
│   │   ├── FeaturedSection.tsx      # ⭐ Featured events
│   │   ├── StateEventsSection.tsx   # 🗺️ All 50 state links
│   │   └── AllEventsSection.tsx     # Full browse with filters
│   └── filters/
│       └── Filters.tsx              # State + Category + Date filters
├── hooks/
│   └── useEvents.ts                 # React hooks for data fetching
├── lib/
│   ├── supabase.ts                  # Supabase clients (anon + admin)
│   ├── db.ts                        # All database queries
│   ├── states.ts                    # All 50 US states data
│   ├── categories.ts                # Category mapping + metadata
│   ├── utils.ts                     # Utility functions
│   └── services/
│       ├── ticketmaster.ts          # Ticketmaster API integration
│       ├── eventbrite.ts            # Eventbrite API integration
│       └── trends.ts                # Google Trends (via SerpApi)
├── types/
│   └── index.ts                     # All TypeScript types
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql   # Database schema
├── .env.example                     # Environment variables template
├── next.config.js                   # Next.js configuration
├── vercel.json                      # Vercel cron job configuration
└── package.json
```

---

## 🔧 Customization

### Mark Events as Featured
In Supabase SQL Editor:
```sql
UPDATE events SET is_featured = true 
WHERE title ILIKE '%your event name%';
```

### Manually Add an Event
```sql
INSERT INTO events (
  title, description, category, city, state, state_code,
  venue, source, source_id, duplicate_key, start_date,
  trending_score, event_url, is_active, is_featured
) VALUES (
  'My Custom Event', 'Event description here', 
  'concert', 'Los Angeles', 'California', 'CA',
  'Staples Center', 'manual', 'custom-001',
  'mycustomevent_2026-07-04_staplescenter_manual',
  '2026-07-04T19:00:00Z',
  80, 'https://tickets.example.com', true, true
);
```

### Adjust Cron Frequency
Edit `vercel.json`:
```json
{
  "crons": [
    { "path": "/api/cron/fetch-events", "schedule": "0 */3 * * *" }
  ]
}
```
This changes to every 3 hours. [Cron syntax reference](https://crontab.guru/)

---

## 🛟 Troubleshooting

**No events showing up?**
- Trigger the cron manually: `curl -H "Authorization: Bearer SECRET" /api/cron/fetch-events`
- Check Vercel function logs for errors
- Verify your API keys are correct in Vercel env vars

**Supabase connection errors?**
- Double-check `NEXT_PUBLIC_SUPABASE_URL` (must include `https://`)
- Verify RLS policies allow public SELECT on `events` table

**Ticketmaster returning 401?**
- API key may not be activated yet — wait 24 hours after registration

**Eventbrite returning 0 events?**
- Eventbrite's free API has limited geographic filtering
- Events will still appear for major cities

---

## 📈 Scaling

When you grow:
1. **Supabase**: Upgrade to Pro ($25/mo) for higher connection limits
2. **Vercel**: Pro plan ($20/mo) removes function timeout limits
3. **Caching**: Already implemented with `Cache-Control` headers + Next.js ISR
4. **Database**: Add connection pooling via Supabase's built-in PgBouncer

---

## 🌐 Live URLs After Deployment

- Homepage: `https://your-app.vercel.app`
- California: `https://your-app.vercel.app/events/california`
- New York: `https://your-app.vercel.app/events/new-york`
- Texas: `https://your-app.vercel.app/events/texas`
- Florida: `https://your-app.vercel.app/events/florida`
- API: `https://your-app.vercel.app/api/events?state=California&category=concert`
- Sitemap: `https://your-app.vercel.app/sitemap.xml`
