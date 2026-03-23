# Deploy Instructions

Two parts: Railway (server) + Vercel (frontend). Takes ~10 minutes.

---

## STEP 1 — Deploy the server to Railway

1. Go to https://railway.app and sign up (free, no credit card needed to start)
2. Click "New Project" → "Deploy from GitHub repo"
3. Create a NEW GitHub repo called `polymarket-server`
4. Upload everything inside the `/server` folder to that repo (index.js, package.json, railway.toml)
5. Import that repo in Railway → Deploy
6. Once deployed, go to your Railway project → Settings → Networking → "Generate Domain"
7. Copy your Railway URL — it looks like: `your-app.up.railway.app`

---

## STEP 2 — Update your frontend with the Railway URL

1. Open `frontend/index.html`
2. Find this line near the bottom:
   ```
   'REPLACE_WITH_YOUR_RAILWAY_WS_URL'
   ```
3. Replace it with your Railway URL, adding `wss://` at the start:
   ```
   'wss://your-app.up.railway.app'
   ```
4. Save the file

---

## STEP 3 — Deploy frontend to Vercel (update your existing site)

1. Go to your existing GitHub repo (nebby285/polymarket-site)
2. Replace ALL files with everything inside the `/frontend` folder
   - index.html (the new one with the Railway URL)
   - vercel.json
   - api/market.js
   - api/price.js
3. Commit → Vercel auto-redeploys

---

## That's it. Your site at poly-pink.vercel.app will now show:
- Live BTC price updating every ~1 second (Chainlink feed, same as Polymarket)
- Live YES/NO odds updating in real time via WebSocket
- Price to beat, countdown timer, payout multipliers
- Auto-switches to next window on settlement

## Railway pricing
- Free trial available, then ~$5/mo for the Hobby plan
- Your server uses very little resources — well within the cheapest tier
