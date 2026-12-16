# Science News (AI-Powered News Aggregator)

## Project Overview

**Science News** is an automated, kid-friendly news aggregator designed for readers ages 10–14. It combines a static web reader, a Node.js feed-processing bot, Gemini AI summarization, and GitHub Actions automation to keep science stories fresh without manual editing.

Built in **Google AI Studio** and published via **GitHub Pages**, the project runs end-to-end with zero database setup:

1. **Configure (`config.json`)**: Choose the topic title, RSS/Atom feed URL, article limit (`maxArticles`), AI summary toggle (`aiSummaries`), Gemini model (`gemini-3.5-flash-lite`), and summarization prompt.
2. **Automate (`.github/workflows/update-site.yml`)**: A GitHub Actions workflow runs every 3 hours (via cron `17 */3 * * *`), on pushes to `main`, or manually from the **Actions** tab.
3. **Fetch & Summarize (`scripts/update-news.mjs`)**: The bot downloads new articles from the configured feed, asks the Gemini API for a plain-text 2-sentence summary of each story, and saves the results to `public/news.json`.
4. **Publish & Read (`index.html` / `server.js`)**: GitHub Pages hosts the static frontend (`index.html` + `news.json`), while `server.js` serves the live preview inside AI Studio on port `3000`.

## Features

- **Automated News & AI Summaries**: Fetches articles from `https://www.snexplores.org/feed` (or any configured RSS/Atom feed) and summarizes them with Gemini when `aiSummaries` is enabled.
- **Kid-Friendly Reader UI** (`index.html`):
  - **Search & Topic Filters**: Filter stories by keyword or category (*All Stories*, *Space & Planets*, *Life & Microbes*, *Physics & Experiments*).
  - **Large Text Toggle**: Increases font sizes for easier reading.
  - **Read Aloud**: Built-in browser text-to-speech (`Listen` / `Stop`) on each article card.
- **AI Studio Preview Server** (`server.js`): Serves `index.html` and `public/news.json` on port `3000` inside AI Studio.
- **Scheduled GitHub Pages Deployment**: Automatically commits updated news and redeploys the site every 3 hours.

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
