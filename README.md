# 🐾 SniffOut — Find Dog-Friendly Spots Near You

> Community-powered discovery platform for dog owners. The dog-owner equivalent of KiddBusy.

---

## What It Is

SniffOut helps dog owners find dog parks, pet-friendly patios, hiking trails, groomers, daycares, vets, and training spots in their city. Free to search, free to submit — dog businesses pay for sponsored placement.

---

## Tech Stack (Zero Build Tools Required)

| Layer       | Choice                  | Monthly Cost  |
|-------------|-------------------------|---------------|
| Frontend    | Vanilla HTML/CSS/JS     | $0            |
| Hosting     | Vercel / Netlify        | $0 (free tier)|
| Database    | Supabase                | $0 (free tier)|
| Auth        | Supabase Auth           | $0            |
| Email       | Resend                  | $0–$20        |
| Payments    | Stripe                  | ~2.9% + 30¢   |
| AI Moderation| Anthropic API          | ~$5–$20       |
| **Total**   |                         | **~$0–$40/mo**|

---

## Deployment: 10 Steps to Live

### 1. Clone / Download Files
```bash
# If using git
git init sniffout && cd sniffout
# Copy index.html, manifest.json, sw.js into the folder
```

### 2. Create a Supabase Project
- Go to https://supabase.com → New Project
- Copy your Project URL and anon key

### 3. Create Database Tables
In Supabase SQL editor:
```sql
-- Spots table
create table spots (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  type text not null,
  city text not null,
  state text not null,
  address text,
  description text,
  website text,
  rating numeric default 0,
  review_count int default 0,
  free boolean default false,
  sponsored boolean default false,
  approved boolean default false,
  tags text[],
  emoji text,
  created_at timestamp default now()
);

-- Reviews table  
create table reviews (
  id uuid primary key default gen_random_uuid(),
  spot_id uuid references spots(id),
  reviewer_name text,
  breed text,
  stars int,
  body text,
  created_at timestamp default now()
);

-- Sponsor leads table
create table sponsor_leads (
  id uuid primary key default gen_random_uuid(),
  business_name text,
  plan text,
  contact_name text,
  email text,
  phone text,
  city text,
  created_at timestamp default now()
);

-- Newsletter subscribers
create table subscribers (
  id uuid primary key default gen_random_uuid(),
  email text unique not null,
  city text,
  state text,
  created_at timestamp default now()
);
```

### 4. Set Up Stripe (for sponsor payments)
- Go to https://stripe.com → Dashboard → API Keys
- Copy your publishable key and secret key
- Create a monthly recurring product at $49, $199, $219

### 5. Set Up Resend (email)
- Go to https://resend.com → API Keys
- Copy your API key
- Add a verified sending domain

### 6. Create .env File
```
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
RESEND_API_KEY=re_...
```

### 7. Add Supabase JS to index.html
Add inside `<head>`:
```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/dist/umd/supabase.min.js"></script>
```

Then initialize at top of your `<script>`:
```javascript
const { createClient } = supabase;
const db = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
```

Replace the static `SPOTS` array with a Supabase query:
```javascript
async function loadSpots(state, city) {
  let q = db.from('spots').select('*').eq('state', state).eq('approved', true);
  if (city) q = q.eq('city', city);
  const { data } = await q;
  return data || [];
}
```

### 8. Add Stripe Payment Button
Replace the "Reserve My Spot" form submit with:
```javascript
async function handleAdvForm(e) {
  e.preventDefault();
  // Create Stripe checkout session via your backend/edge function
  const stripe = Stripe(STRIPE_PUBLISHABLE_KEY);
  const { sessionId } = await fetch('/api/create-checkout', {
    method: 'POST',
    body: JSON.stringify({ plan: selectedPlan, email: contactEmail })
  }).then(r => r.json());
  stripe.redirectToCheckout({ sessionId });
}
```

### 9. Deploy to Vercel
```bash
# Install Vercel CLI (one time)
npm i -g vercel

# Deploy from project folder
vercel

# Follow prompts, get a live URL instantly
# Custom domain: vercel domains add sniffout.app
```

### 10. Verify PWA
- Open Chrome DevTools → Application → Manifest (should show green checkmarks)
- Test install prompt on mobile Safari / Chrome

---

## Monetization Architecture

### Revenue Stream 1: Sponsored Listings — $49/mo
Dog businesses pay to be pinned at the top of search results with a badge.
**Projection:** 10 sponsors = $490/mo | 50 sponsors = $2,450/mo

### Revenue Stream 2: Banner Ads — $199/mo
Full-width banner above all results, seen by every visitor in that city.
**Projection:** 5 cities × 1 banner each = $995/mo

### Revenue Stream 3: Bundle — $219/mo  
Sponsored + Banner. Best value for high-volume businesses.

### Revenue Stream 4: Affiliate Links (passive)
Link to:
- Chewy (dog food/supplies) — ~4% commission
- BarkBox — referral bonus per sign-up
- Rover.com — pet sitter booking referrals
- Amazon pet supplies via Associates program

### Revenue Stream 5: Featured City Guides (future)
Charge $299 for a sponsored "Best of [City] for Dog Owners" editorial.

### Breakeven: ~8 sponsors at $49/mo covers $40/mo infra costs.

---

## File Structure
```
sniffout/
├── index.html       # Entire SPA — all pages, components, JS
├── manifest.json    # PWA manifest
├── sw.js            # Service worker (offline support)
├── .env.example     # Environment variable template
└── README.md        # This file
```

---

## KiddBusy → SniffOut: What We Improved

| Area | KiddBusy | SniffOut |
|------|----------|----------|
| Design | Emoji-heavy, basic | Refined editorial, premium feel |
| Filter rail | Sticky but minimal | Sticky + scrollable chips |
| Category browse | None before search | Browse grid before searching |
| Hero stats | None | Social proof (1,240+ spots, 12k+ users) |
| Cards | Basic info | Rating + location + tags + accessibility |
| Detail view | Basic | Full description + reviews + actions |
| Banner ad slot | Static | Contextual (shows after search results) |
| Accessibility | Minimal | ARIA labels, keyboard nav, roles |
| PWA | No | Yes — installable, offline shell |
| Mobile nav | Responsive CSS only | Proper slide-in drawer |

---

## One-Paragraph Pitch

SniffOut is the go-to discovery platform for America's 90 million dog owners, helping them find dog parks, pet-friendly restaurants, groomers, trails, and more in their city — all curated by the dog-owner community. Local pet businesses (groomers, daycares, vets, dog bars) pay $49–$219/month to be featured at the top of search results, creating a self-sustaining local ad marketplace. Built as a lightweight PWA, SniffOut works perfectly in any mobile browser and installs like a native app without an App Store — making it one of the fastest and cheapest paths to a defensible local media business in the $136B US pet industry.

---

*Built with ❤️ by the SniffOut team · hello@sniffout.app*
