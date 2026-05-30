# Randstad New Zealand — Job Application Portal

Static website: `index.html`, `apply.html`, `categories.html`, `documents.html`, `review.html`, `success.html`, `faq.html`, plus `style.css` and `script.js` at the **repository root** (required for GitHub Pages).

## How applications are sent

1. Applicant completes the form in the browser.
2. On **Review**, they click **Open email app & send application**.
3. Their **email app opens** with the full application addressed to **workschengenhr@gmail.com**.
4. They **attach** CV and documents, then press **Send** in the email app.
5. A **success** page confirms their reference number and offers **Open email again** if needed.

No backend, API keys, or server required.

## Deploy to GitHub Pages

**Option A — GitHub Actions (recommended)**

1. Push to `main` or `master`.
2. Repo **Settings** → **Pages** → **Build and deployment** → Source: **GitHub Actions**.
3. The workflow deploys the site files from the repository root.

**Option B — Branch deploy**

1. Push to `main`.
2. **Settings** → **Pages** → Source: branch `main`, folder **/ (root)**.

## Deploy to Vercel

1. Import the GitHub repo on [vercel.com](https://vercel.com).
2. Framework: **Other**, root directory: **/** (default).
3. Deploy — `vercel.json` is already configured.

## Run locally

```bash
npx --yes serve .
```

Then open the URL shown (e.g. `http://localhost:3000`). You can also open `index.html` directly in a browser.
