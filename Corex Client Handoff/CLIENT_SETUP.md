# Publish your website — step by step

Your website is ready. It's a single self-contained file — no coding, no setup, no build step.
Follow either option below to put it online for free. It takes about 10 minutes.

**What's in this folder** (don't rename anything):
- `index.html` — your website (all images are already inside it)
- `vercel.json` — settings (leave it as is)

---

## Option A — GitHub + Vercel (recommended)

Keeps a copy on GitHub and puts it online with Vercel. Later, updating the file on GitHub updates
the live site automatically.

### Part 1 — Put the files on GitHub
1. Go to **github.com** and create a free account (skip if you have one). Sign in.
2. Click the **+** at the top right → **New repository**.
3. Name it, e.g. `corex-website`. Choose **Public**. Click **Create repository**.
4. On the next page click the link **"uploading an existing file"**.
5. Drag both files from this folder — **`index.html`** and **`vercel.json`** — into the upload area.
6. Click the green **Commit changes** button.

### Part 2 — Put it online with Vercel
7. Go to **vercel.com** → **Sign Up** → **Continue with GitHub** (same account).
8. Click **Add New… → Project**.
9. Find your `corex-website` repository and click **Import**.
10. Leave every setting as it is — **Framework Preset: Other**, Build/Output/Install empty.
11. Click **Deploy** and wait about a minute.
12. Done — you get a live link like `https://corex-website.vercel.app`. 🎉

> If the repository list doesn't appear on Vercel, open
> **https://github.com/apps/vercel/installations/new**, choose your account → **All repositories** →
> **Install**, then return to step 8.

---

## Option B — Fastest (no GitHub)

1. Go to **vercel.com** and create a free account.
2. Open **vercel.com/new**.
3. Drag **this whole folder** onto the page where it says you can drop a folder.
4. Click **Deploy**. You get a live link in seconds.

(No auto-update with this option — to change the site later, drag the folder again.)

---

## Use your own domain (optional)
In your Vercel project → **Settings** → **Domains** → type your domain → **Add**, then follow the
instructions at your domain provider.

## Updating later
- **Option A:** upload the changed `index.html` to the same GitHub repository — Vercel redeploys
  automatically within a minute.
- **Option B:** drag the folder onto vercel.com/new again.
