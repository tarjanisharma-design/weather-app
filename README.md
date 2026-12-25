# SKYCRED · Weather

> Check the sky’s credit score before you step out.

SKYCRED is a single-page, CRED-styled weather lookup. Search any city worldwide — or tap one of ten popular cities — and get the current conditions on a dark “credit card” with a plain-language mood verdict and what-to-wear advice.

It is a zero-build static site: one `index.html` (inline CSS and JS), self-hosted fonts, and a favicon. It calls WeatherAPI.com’s `current.json` endpoint directly from the browser. There is no backend, framework, bundler, analytics, or browser storage.

## What’s inside

- **Current conditions card** — city, region/country, local time in the city’s timezone, condition icon, rounded temperature, “Feels like”, condition text, humidity, unrounded wind in kph, and raw UV index.
- **Sky Mood** — eight ordered rules turn raw temperature, humidity and wind into an emoji, label and one-line verdict. The rules use the unrounded API values.
- **Ten popular cities** — Mumbai, Delhi, Bengaluru, Hyderabad, Chennai, Kolkata, Pune, Ahmedabad, New York, London. Mumbai loads by default.
- **Developer receipt** — the API response in Formatted JSON (2-space indent) and Raw JSON (minified), in a scrollable box, with one-click copy (“Copied!” for 1.2 s).
- **Clear states** — gold loading spinner, API error message, and network error message; the previous card and JSON are hidden on every new fetch.

## Project structure

```
.
├── index.html          # Markup, styles, and app logic (inline)
├── favicon.svg         # Cloud-on-gradient-tile icon
├── vercel.json         # Security + font caching headers
├── assets/fonts/       # Self-hosted latin subsets (OFL): Space Grotesk, Manrope,
│                       # Instrument Serif Italic, JetBrains Mono
├── .env.example        # Template for local secrets
└── .gitignore          # Keeps .env out of git
```

## Run locally

No install or build step is required. Open `index.html` in a browser, or serve this folder with any static file server:

```powershell
# Any static server works; for example, with Python:
python -m http.server 4173
```

Then visit `http://localhost:4173`.

## Configuration

- The WeatherAPI key lives in the inline script in `index.html` (as required by the v1 spec) and is mirrored in `.env` as `WEATHER_API_KEY`.
- `.env` also holds local deployment credentials (`GITHUB_TOKEN`, `VERCEL_TOKEN`) and is gitignored. It is **not** deployed to Vercel.
- A browser-side API key is visible to anyone who opens the page. Use your own WeatherAPI.com key for a production rebuild; the free plan covers 100,000 calls/month.
- The app sends only `key` and `q` to `https://api.weatherapi.com/v1/current.json` — no `aqi`, no `lang`, no caching, no stored data.
- **Delhi disambiguation:** WeatherAPI’s geocoder resolves a bare `Delhi` to Delhi, Ontario (Canada). The chip and input still read “Delhi”, but that one query is qualified as `Delhi, India` so it returns the Indian capital. Specific queries such as `Delhi, Ontario` or `New Delhi` pass through unchanged.

## API response viewer

Each successful search renders the exact response body twice:

- **Formatted JSON** — `JSON.stringify(data, null, 2)`, syntax-coloured for readability
- **Raw JSON** — `JSON.stringify(data)`, minified on one line

The Copy button copies the active view to the clipboard (with a legacy fallback) and shows “Copied!” for 1.2 seconds.

## Sky Mood rules

Evaluated top to bottom; first match wins. Uses raw temperature, humidity and wind only.

| # | Rule | Emoji | Label | Advice |
|---|------|-------|-------|--------|
| 1 | temp ≥ 36 °C | 🔥 | Scorching Mode | Blazing hot — hydrate and stay indoors. |
| 2 | temp ≤ 8 °C | 🥶 | Freeze Frame | Bone-chilling cold — bundle up tight. |
| 3 | 20–28 °C, humidity < 60%, wind < 15 kph | 😎 | Blissful & Breezy | Textbook perfect weather — go outside. |
| 4 | humidity ≥ 80% | 💦 | Sticky Situation | Heavy, humid air — expect some sweat. |
| 5 | wind ≥ 30 kph | 🌪️ | Wild & Windy | Strong gusts — hold onto your hat. |
| 6 | temp > 28 °C | ☀️ | Warm & Sunny | Pleasant warmth, light layers work. |
| 7 | temp < 20 °C | 🧥 | Cool & Crisp | A light jacket will serve you well. |
| 8 | anything else | 🙂 | Mild Mood | Nothing extreme — a balanced day ahead. |

## Live site & deploying

- **Live:** [skycred-weather-app.vercel.app](https://skycred-weather-app.vercel.app/)
- **Source:** [github.com/tarjanisharma-design/weather-app](https://github.com/tarjanisharma-design/weather-app)

The repository is a plain static site, so Vercel detects it with no framework or build settings. There are no environment variables to configure on Vercel; the WeatherAPI key is inline in `index.html` for v1. To redeploy, import the GitHub repository into Vercel (or run `vercel --prod` with the Vercel CLI).

## Credits

Powered by [WeatherAPI.com](https://www.weatherapi.com/). Not a real credit score, just vibes.
