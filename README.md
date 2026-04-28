# CareerForge-Pro-app
### ATS-Proof Resume Generator & Job Matcher
**By Zaalima Development Pvt. Ltd.**

---

## What's inside

| File | Purpose |
|------|---------|
| `index.html` | Full single-file app — UI + live Claude API |
| `README.md` | This file — setup, GitHub, deployment |

---

## Quick start (local)

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox).
2. The app calls the Anthropic API directly from the browser — **no backend needed** for the core AI features.
3. The API key is handled by Claude's built-in proxy when running inside Claude.ai artifacts. For standalone deployment, see **API Key Setup** below.

---

## API Key Setup (standalone deployment)

When running outside Claude.ai, add your key to the fetch call in `index.html`:

```js
const resp = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "x-api-key": "YOUR_ANTHROPIC_API_KEY",   // ← add this line
    "anthropic-version": "2023-06-01",
    "anthropic-dangerous-direct-browser-access": "true"
  },
  ...
});
```

> ⚠️ Never commit your API key to GitHub. Use environment variables or a backend proxy in production.

---

## PDF Export (Puppeteer — Week 3 feature)

Install the PDF backend:

```bash
npm init -y
npm install puppeteer express cors
```

Create `server.js`:

```js
const express = require('express');
const puppeteer = require('puppeteer');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

app.post('/pdf', async (req, res) => {
  const { html } = req.body;
  const browser = await puppeteer.launch({ args: ['--no-sandbox'] });
  const page = await browser.newPage();
  await page.setContent(html, { waitUntil: 'networkidle0' });
  const pdf = await page.pdf({ format: 'A4', printBackground: true });
  await browser.close();
  res.set('Content-Type', 'application/pdf');
  res.send(pdf);
});

app.listen(3001, () => console.log('PDF server running on :3001'));
```

Run: `node server.js`

---

## Stripe Integration (Week 3 — payments)

```bash
npm install stripe
```

Add webhook endpoint to `server.js`:

```js
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

app.post('/create-checkout', async (req, res) => {
  const session = await stripe.checkout.sessions.create({
    mode: 'subscription',
    line_items: [{ price: 'PRICE_ID_HERE', quantity: 1 }],
    success_url: 'http://localhost:3000/success',
    cancel_url: 'http://localhost:3000/',
  });
  res.json({ url: session.url });
});
```

---

## Linking VSCode to GitHub — Step by Step

### Step 1 — Install Git
```bash
# Check if Git is installed
git --version

# If not installed — macOS:
xcode-select --install

# Windows: download from https://git-scm.com/download/win
# Linux:
sudo apt install git
```

### Step 2 — Configure Git identity
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Step 3 — Create a GitHub repository
1. Go to **github.com** → click the **+** button → **New repository**
2. Name it `careerforge-pro`
3. Set to **Public** or **Private**
4. Do NOT initialize with README (you already have one)
5. Click **Create repository**
6. Copy the repo URL — looks like: `https://github.com/yourusername/careerforge-pro.git`

### Step 4 — Initialize Git in your project folder
Open the `careerforge-pro` folder in VSCode, then open the Terminal (`Ctrl+`` ` `` or `Cmd+`` ` ``):

```bash
git init
git add .
git commit -m "Initial commit — CareerForge Pro"
```

### Step 5 — Link to GitHub and push
```bash
git remote add origin https://github.com/yourusername/careerforge-pro.git
git branch -M main
git push -u origin main
```

### Step 6 — Sign in to GitHub inside VSCode
1. Open the **Source Control** panel in VSCode (left sidebar, the branching icon)
2. Click **Sign in to GitHub**
3. Follow the browser authentication flow
4. After signing in, VSCode shows your branch and sync status in the bottom bar

### Step 7 — Daily workflow in VSCode

After making changes:

| Action | VSCode UI | Terminal equivalent |
|--------|-----------|---------------------|
| Stage changes | Click **+** next to files in Source Control | `git add .` |
| Commit | Type message → click ✓ | `git commit -m "message"` |
| Push to GitHub | Click **Sync** (↑↓ icon in bottom bar) | `git push` |
| Pull latest | Click **Sync** | `git pull` |

### Step 8 — Use .gitignore to protect secrets
Create a `.gitignore` file in your project root:

```
node_modules/
.env
.DS_Store
*.log
dist/
```

And put your API key in a `.env` file (never committed):
```
ANTHROPIC_API_KEY=sk-ant-...
STRIPE_SECRET_KEY=sk_live_...
```

---

## Deployment options

| Platform | Command | Notes |
|----------|---------|-------|
| **GitHub Pages** | Push `index.html` to `main` → Settings → Pages | Free, instant, no backend |
| **Vercel** | `npx vercel` in project folder | Free tier, auto-deploys on push |
| **Netlify** | Drag folder to netlify.com/drop | Free, instant |
| **Railway** | `railway up` | For Node.js backend (PDF/Stripe) |

For GitHub Pages (simplest):
1. Go to your repo on GitHub
2. Settings → Pages → Source: **Deploy from branch** → `main` → `/ (root)`
3. Your app is live at `https://yourusername.github.io/careerforge-pro`

---

## Project structure (full build)

```
careerforge-pro/
├── index.html          ← Full frontend app
├── server.js           ← PDF + Stripe backend (Week 3)
├── package.json        ← Node dependencies
├── .env                ← API keys (never commit!)
├── .gitignore          ← Excludes .env + node_modules
└── README.md           ← This file
```

---

## Week-by-week build checklist

- [x] **Week 1** — Resume builder UI + live preview
- [x] **Week 2** — AI Writer with Claude streaming + ATS scoring
- [ ] **Week 3** — Puppeteer PDF export + Stripe checkout
- [ ] **Week 4** — Cover Letter Generator + user dashboard persistence

---

*CareerForge Pro — Zaalima Development Pvt. Ltd. · Confidential*
