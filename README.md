# Signal Bridge

Signal Bridge is a data and analytics stack for studying how news signals relate to market or entity events. It combines a PySpark-based ingestion and enrichment pipeline with a static keyword event-study dashboard you can open in a browser.

## Repository layout

| Path | Description |
|------|-------------|
| `notebooks/data-pipeline.ipynb` | End-to-end pipeline: environment setup, Spark, external APIs, and MongoDB export. |
| `web/index.html` | Dashboard served at `/` when the site root is `web` (e.g. Vercel). |
| `web/keyword-dashboard.html` | Same UI as `index.html` (alternate filename). |
| `docs/index.html` | Same UI for GitHub Pages when the source is the `/docs` folder. |

## Prerequisites

- Python 3 with Jupyter
- Java 17 (for Spark)
- PySpark and related drivers as used in the notebook
- MongoDB on `localhost:27017` (or adjust connection strings in the notebook)

The notebook uses the MongoDB database name `signal_bridge` and collection `news_c1` by default. Change `MONGO_DB` and collection variables if your deployment uses different names.

## Quick start

1. Open `notebooks/data-pipeline.ipynb` in Jupyter or VS Code and run cells from the top, updating paths (for example `JAVA_HOME`) for your machine.
2. Open `web/index.html` in a browser for the dashboard (or `web/keyword-dashboard.html`; they are the same).

## Host the dashboard online (no local server)

The dashboard is plain HTML/CSS/JS. To get a **public URL** you can open from any device—without running Python or `file://` locally—put it on a static host.

### Vercel (recommended)

1. Push this repo to GitHub (if it is not already).
2. In [Vercel](https://vercel.com), **Add New Project** → import the repository.
3. Under **Project Settings** → **General** → **Root Directory**, set it to **`web`** and save.
4. Leave **Build Command** empty (no build needed). Deploy.

After deploy, Vercel gives you a URL like `https://<project>.vercel.app` that loads `web/index.html` at `/`.

### GitHub Pages

This repo includes `docs/index.html` (same as the dashboard). On GitHub: **Settings** → **Pages** → **Build and deployment** → **Deploy from a branch** → branch `main`, folder **`/docs`**. Save and wait for the green check; the site URL will be like `https://<user>.github.io/<repo>/`.

### One-off preview from your machine

With [Vercel CLI](https://vercel.com/docs/cli): `cd web && npx vercel` — useful for a quick share link without connecting GitHub.

## License

Add a license file if you plan to publish this repository publicly.
