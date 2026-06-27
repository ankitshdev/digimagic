# Privacy Policy hosting (GitHub Pages)

This folder contains `index.html` — the public Privacy Policy page for
**Magic Coloring Book for Kids** (DigiMagic). Google Play requires a public Privacy Policy
URL for kids apps. GitHub Pages hosts it for free.

## Before you publish
- Open `index.html` and confirm the **contact email** (currently `ankitsharma.dv@gmail.com`).
  Change it if you want a dedicated support address. It is shown publicly.

## Option A — GitHub website (no command line)
1. Go to https://github.com/new and create a **public** repo, e.g. `magic-coloring-privacy`.
2. On the new repo page, click **uploading an existing file**.
3. Drag in `index.html` from this folder and **Commit** it.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, Source = **Deploy from a branch**;
   Branch = **main**, folder = **/ (root)**; click **Save**.
6. Wait ~1 minute, then refresh. Your live URL appears at the top, like:
   `https://<your-username>.github.io/magic-coloring-privacy/`
7. That URL is what you paste into the Play Console (and into the app listing).

## Option B — Command line (git + GitHub CLI)
```bash
cd "privacy-policy"
git init
git add index.html
git commit -m "Add privacy policy"
gh repo create magic-coloring-privacy --public --source=. --push
# Then enable Pages:
gh api -X POST repos/:owner/magic-coloring-privacy/pages -f source.branch=main -f source.path=/
```
Live URL: `https://<your-username>.github.io/magic-coloring-privacy/`

## After publishing
- [ ] Verify the URL loads on a phone browser.
- [ ] Paste the URL into Play Console → **App content → Privacy policy**.
- [ ] Keep the repo public (Play's review crawler must reach it).
- [ ] If you change the policy later, edit `index.html`, update the "Last updated" date,
      and commit — the page updates automatically.
