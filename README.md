# Science News (AI-Powered News Aggregator)

A clean, kid-friendly science news website that fetches articles from RSS/Atom feeds, generates bite-sized 2-sentence summaries for ages 10–14 using Gemini (`gemini-3.5-flash-lite`), and publishes updates automatically to GitHub Pages.

## Features

- **Automated News & AI Summaries**: `scripts/update-news.mjs` reads the feed in `config.json`, summarizes articles with the Gemini API when `aiSummaries` is `true`, and writes them to `public/news.json`.
- **Kid-Friendly Reader UI** (`index.html`):
  - **Search & Topic Filters**: Filter stories by keyword or category (*All Stories*, *Space & Planets*, *Life & Microbes*, *Physics & Experiments*).
  - **Large Text Toggle**: Increases font sizes for easier reading.
  - **Read Aloud**: Built-in browser text-to-speech (`Listen` / `Stop`) on each article card.
- **AI Studio & Express Server** (`server.js`): Serves the site and `public/news.json` on port `3000` in AI Studio.
- **Scheduled Publishing**: GitHub Actions (`.github/workflows/update-site.yml`) refreshes news every 3 hours and deploys to GitHub Pages.

> **Note:** Duplicate-article memory is intentionally disabled in `scripts/update-news.mjs` (`alreadySaved` returns `false` until Project 4).

## Project Structure

| File | What it does |
| --- | --- |
| `index.html` | The Science News frontend with search, topic filters, Large Text mode, and Read Aloud. |
| `server.js` | Express server used in AI Studio to serve `index.html` and `public/news.json` on port `3000`. |
| `public/news.json` | Saved articles and AI summaries displayed by the website. |
| `config.json` | Settings for topic title, RSS `feedUrl`, `maxArticles`, `aiSummaries`, Gemini `model`, and `summaryPrompt`. |
| `scripts/update-news.mjs` | News bot that fetches the feed, requests Gemini summaries, and updates `public/news.json`. |
| `.github/workflows/update-site.yml` | GitHub Actions workflow that runs the bot and deploys the site to GitHub Pages. |
| `.env.example` | Environment variable template showing `GEMINI_API_KEY=`. |

## Deploying to GitHub Pages

1. Push/sync your AI Studio project to a **Public** GitHub repository (required for free GitHub Actions and GitHub Pages).
2. **Add your Gemini API key** (unless `"aiSummaries": false` in `config.json`):
   - Generate a key in [Google AI Studio](https://aistudio.google.com/apikey).
   - In GitHub, go to **Settings > Secrets and variables > Actions > New repository secret**.
   - Set **Name** to `GEMINI_API_KEY` and paste your key as the **Secret**.
3. **Enable GitHub Pages**:
   - Go to **Settings > Pages**.
   - Under **Build and deployment > Source**, select **GitHub Actions**.
4. **Run the workflow**:
   - Go to **Actions > Update and publish site > Run workflow** (or push to `main`).
   - Once complete, your live URL appears on the workflow run page and in **Settings > Pages**.

## Topic Feeds

| Topic | `feedUrl` |
| --- | --- |
| Science (written for ages 10–14) | `https://www.snexplores.org/feed` |
| Space | `https://www.nasa.gov/news-release/feed/` |
| Tech and startups (teacher check for suitability) | `https://techcrunch.com/feed/` |

Part of the JetLearn **AI Architects** course, Projects 1–4.
