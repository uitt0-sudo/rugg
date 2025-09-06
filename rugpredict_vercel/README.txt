
# RugPredict – Vercel Static Deploy

This is a static site (single `index.html`). No build steps needed.

## Deploy options

### A) Drag & Drop
1) Go to https://vercel.com/new
2) Click **Import Project** → **Upload**.
3) Drag the entire folder in this ZIP (with `index.html` and `vercel.json`) into Vercel.
4) Click **Deploy**.

### B) Git
1) Create a new GitHub repo and upload these two files: `index.html`, `vercel.json`.
2) On Vercel → **New Project** → import that repo → **Framework Preset: Other** → **Build & Output Settings**: leave empty (no build).
3) Deploy.

If you see a 404, it usually means the project didn't contain an `index.html` at the root, or Vercel detected a wrong framework. The included `vercel.json` also rewrites any path to `/index.html`.
