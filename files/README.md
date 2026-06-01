# GSL Marketing Mirror — with live Meta Ads data

A marketing dashboard for Get Set Learn. The **Performance** page pulls **live data from your Meta Ads account** through a secure serverless proxy; every other page (Events, Content, Design, Social, Website, Overview) runs on local in-browser data.

## How it works (and why it's built this way)

```
Browser (index.html)  ──fetch──>  /api/meta  ──Graph API──>  Meta
   dashboard UI                  serverless fn               (your account)
                                 holds the TOKEN
```

The Meta access token lives **only on the server** (a Vercel environment variable). It is never sent to the browser, so no one viewing the page can read it or touch your ad account. A standalone HTML file cannot do this safely — that is why the live version needs Vercel's serverless functions.

When the dashboard is opened **without the backend** (e.g. a local file double-click, or before env vars are set), the Performance page automatically falls back to sample data and shows a "Sample data" badge, so nothing ever breaks.

## Files

```
.
├── index.html        # the dashboard (React via CDN, single file)
├── api/
│   └── meta.js        # serverless proxy to the Meta Graph API
├── vercel.json        # function config
├── package.json
├── .env.example       # the two env vars you need
└── .gitignore
```

## Deploy to Vercel

### 1. Get a Meta access token (with `ads_read`)

The robust option is a **System User token** (it does not expire):

1. Go to **business.facebook.com → Business Settings**.
2. **Users → System Users → Add** (or pick an existing one). Give it a name like "GSL Dashboard".
3. **Add Assets → Ad Accounts →** select **Get Set Learn 2** → grant **View performance** (read) access.
4. Click **Generate New Token**, choose your app, tick the **`ads_read`** permission, and generate.
5. Copy the token. Use `ads_read` only — read-only means the dashboard can never modify or spend.

(Quick alternative for testing: Graph API Explorer → request `ads_read` → generate a user token. These expire in ~60 days, so System User tokens are better for production.)

### 2. Get your ad account ID

It's **556917763746521** (the "Get Set Learn 2" account). The proxy accepts it with or without the `act_` prefix.

### 3. Push and deploy

```bash
# from this folder
npm i -g vercel        # if you don't have the CLI
vercel                 # first deploy (links the project)
```

Or connect the GitHub repo in the Vercel dashboard.

### 4. Add the environment variables

In **Vercel → your project → Settings → Environment Variables**, add:

| Name | Value |
|------|-------|
| `META_ACCESS_TOKEN` | the token from step 1 |
| `META_AD_ACCOUNT_ID` | `556917763746521` |

Add them to **Production** (and Preview/Development if you want live data there too), then **redeploy** so they take effect.

### 5. Open the site

The Performance page should now show a green **"Live from Meta"** badge with your real campaigns, KPIs and charts. It refreshes automatically every ~90 seconds, and there's a manual refresh button next to the badge.

## Local development

```bash
cp .env.example .env.local   # paste your real token into .env.local
vercel dev                   # serves index.html + /api/meta locally
```

## Notes

- **Data freshness:** Meta's insights are near-real-time, not instant — Meta itself aggregates with a short delay, and spend can keep finalising for a day or two. The dashboard polls every ~90s so it stays current within Meta's own update cadence.
- **Date range:** the Month / All-time toggle maps to Meta's `last_30d` / `lifetime`.
- **Read-only:** the live campaign table does not edit Meta. To pause campaigns or change budgets, use Meta Ads Manager. Write-back (pause/resume from the dashboard) can be added deliberately later if you want it.
- **Other accounts:** to point at a different ad account, just change `META_AD_ACCOUNT_ID`.
- **Security:** never commit `.env.local`; if a token leaks, revoke it in Business Settings and generate a new one.
- **Production polish (optional):** the dashboard uses React + Tailwind + Babel from CDNs (hence the two harmless console warnings). For a fully precompiled build with those removed, the app can be ported to a bundled setup later.
