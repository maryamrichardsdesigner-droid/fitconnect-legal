# FitConnect — Legal site

Static site that hosts the Privacy Policy and Terms of Service for the
FitConnect mobile app. Published via **GitHub Pages**.

## What's here

```
legal/
├── _config.yml   # Jekyll config (uses default `minima` theme)
├── index.md      # Landing page with links to privacy + terms
├── privacy.md    # Privacy Policy
├── terms.md      # Terms of Service
└── README.md     # this file
```

Apple's App Review requires both URLs to be reachable, return real (not
placeholder) content, and load over HTTPS. GitHub Pages provides HTTPS
automatically.

## Two ways to publish

### Option A — Standalone repo (recommended)

Easiest. Create a new GitHub repo whose entire content is this `legal/`
folder.

```bash
# from /Users/maryamrichards/Developer/FitConnect
cd legal

# initialize a fresh repo here
git init
git add .
git commit -m "Initial: privacy policy + terms"

# create a GitHub repo and push (replace maryamrichardsdesigner-droid with your GitHub user)
gh repo create maryamrichardsdesigner-droid/fitconnect-legal --public --source . --remote origin --push

# then open the repo on github.com → Settings → Pages
#   Source: Deploy from a branch
#   Branch: main / (root)
# Save. After ~1 minute the site will be live at:
#   https://maryamrichardsdesigner-droid.github.io/fitconnect-legal/
```

URLs you'll then put in `app.json`:
- `https://maryamrichardsdesigner-droid.github.io/fitconnect-legal/privacy/`
- `https://maryamrichardsdesigner-droid.github.io/fitconnect-legal/terms/`

### Option B — Subdirectory of an existing repo

If you'd rather host this inside the main `FitConnect` repo, GitHub Pages
can serve from `/docs` on the default branch. Move the `legal/` folder
contents to `/docs` and configure Pages → Source → `main` branch, `/docs`
folder.

URLs would be:
- `https://maryamrichardsdesigner-droid.github.io/<repo-name>/privacy/`
- `https://maryamrichardsdesigner-droid.github.io/<repo-name>/terms/`

This is fine but **note**: the FitConnect repo is currently private. GitHub
Pages on a private repo requires a paid GitHub plan. Option A is free.

## Custom domain (optional, future)

If you eventually buy `fitconnect.app`:

1. In your DNS provider, add a CNAME record:
   `legal.fitconnect.app` → `maryamrichardsdesigner-droid.github.io`
2. In the legal repo, create a file named `CNAME` (no extension) with one
   line: `legal.fitconnect.app`
3. Enable HTTPS in GitHub Pages settings (auto-issued via Let's Encrypt).

Then your URLs become `https://legal.fitconnect.app/privacy/` etc.

## Updating `app.json` after the site is live

The `extra` block in `/Users/maryamrichards/Developer/FitConnect/app.json` currently has
placeholder URLs (`https://fitconnect.app/privacy`, `…/terms`). Replace
them with the real GitHub Pages URLs:

```json
"extra": {
  "privacyPolicyUrl": "https://maryamrichardsdesigner-droid.github.io/fitconnect-legal/privacy/",
  "termsOfServiceUrl": "https://maryamrichardsdesigner-droid.github.io/fitconnect-legal/terms/"
}
```

Verify both URLs in a browser before submitting to App Review.

## Caveat — not legal advice

These documents are reasonable boilerplate aimed at App Store / Play Store
acceptability. They are not a substitute for review by a lawyer in your
jurisdiction. If FitConnect grows or you take payments, get a proper legal
review. The phone number, contact email, and governing-law clauses can all
be adjusted to match your real situation.
