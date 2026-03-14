# KScents Store
**Developed by WizDevTech Business Solutions**
Support: support@wizdevtech.com

---

## Project Structure

```
kscents/
├── public/
│   └── index.html          ← Customer storefront
├── admin/
│   └── admin.html          ← Admin panel (upload photos, manage orders, etc.)
├── api/
│   ├── server.js           ← Express.js API backend
│   ├── package.json
│   └── .env.example        ← Copy to .env and configure
└── db/
    └── schema.sql          ← PostgreSQL schema + seed data
```

---

## Quick Start (No Backend — Demo Mode)

The storefront and admin panel work fully **without a backend** using demo/static mode:
1. Open `public/index.html` in a browser — full storefront works
2. Open `admin/admin.html` — admin panel works with demo password: `KScents2024!`
3. Products, cart, checkout all function (orders are simulated)

---

## Full Deployment: Cloudflare Pages + PostgreSQL

### Step 1: Set Up PostgreSQL Database

Options (all work with Cloudflare):
- **Supabase** (free tier): https://supabase.com — creates Postgres + connection URL
- **Neon** (free serverless Postgres): https://neon.tech
- **Railway**: https://railway.app

After creating your database:
```bash
psql YOUR_DATABASE_URL < db/schema.sql
```

### Step 2: Deploy the API Backend

Options:
- **Cloudflare Workers** with `@neondatabase/serverless` (recommended)
- **Railway** or **Render** (deploy `api/` as Node.js app)
- **Fly.io**

For Railway/Render:
```bash
cd api
cp .env.example .env
# Edit .env with your DATABASE_URL, ADMIN_SECRET, etc.
npm install
npm start
```

### Step 3: Push to GitHub

```bash
git init
git add .
git commit -m "KScents Store — WizDevTech"
git remote add origin https://github.com/YOUR_USERNAME/kscents-store.git
git push -u origin main
```

### Step 4: Deploy to Cloudflare Pages

1. Go to **Cloudflare Dashboard → Pages → Create Project**
2. Connect your GitHub repository
3. Build settings:
   - **Framework**: None (static site)
   - **Build command**: *(leave blank)*
   - **Build output directory**: `public`
4. Click **Deploy**

Your site will be live at: `https://kscents.pages.dev`

### Step 5: Configure the API URL

After deploying your API backend, update **one line** in both HTML files:

In `public/index.html` (line ~250):
```javascript
const API_BASE = 'https://your-api-url.com';
```

In `admin/admin.html` (line ~250):
```javascript
const API_BASE = 'https://your-api-url.com';
```

### Step 6: Add Admin Panel to Cloudflare Pages

Copy `admin/admin.html` into your `public/` folder before deploying:
```bash
cp admin/admin.html public/admin.html
```
Access at: `https://kscents.pages.dev/admin.html`

---

## Payment Configuration

Update payment handles in `public/index.html` under `PAYMENT_CONFIG`:

```javascript
const PAYMENT_CONFIG = {
  cashapp: { handle: '$YourHandle',  link: 'https://cash.app/$YourHandle', ... },
  paypal:  { handle: 'paypal.me/You', link: 'https://paypal.me/You', ... },
  zelle:   { handle: '321-460-8761', link: null, ... },
  venmo:   { handle: '@YourVenmo',   link: 'https://venmo.com/YourVenmo', ... }
};
```

---

## Admin Panel Usage

1. Go to `/admin.html` on your deployed site
2. Password: `KScents2024!` (demo) or your `ADMIN_SECRET` from `.env`
3. **Products tab**: Add/edit products, upload photos
4. **Orders tab**: View orders, update status (Pending → Confirmed → Shipped → Delivered)
5. **Feedback tab**: Approve/reject customer reviews before they appear on storefront
6. **Messages tab**: View contact form submissions, reply via email

---

## Customizing Payment Handles

Before going live, update these in `index.html`:
- Cash App: Change `$KScents` to your actual Cash App tag
- PayPal: Change `paypal.me/KScents` to your PayPal.me link
- Zelle: Phone `321-460-8761` is already configured
- Venmo: Change `@KScents` to your Venmo handle

---

## Support

**WizDevTech Business Solutions**
Email: support@wizdevtech.com
