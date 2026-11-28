# Garmin Sleep & Training Dashboard

A personal Streamlit dashboard built on my own Garmin data. Each screen answers a plain-language question: *How recovered am I? When should I be asleep tonight? What workout should I do today? Am I getting fitter?* Garmin Connect, by contrast, spreads raw metrics across dozens of screens.

<!-- TODO: add a screenshot or GIF here, e.g. ![Today tab](docs/today.png) -->

## Features

- **Today:** last night's sleep, a recovery check, tonight's recommended bedtime and a suggested workout (sport, intensity, finish-by time), all on one screen.
- **Sleep:** sleep stages, weekly sleep debt against my personal sleep need, and the habits that actually move my sleep score.
- **Bedtime planning around classes:** paste a class schedule from a student portal and the app works out the first class each day, then plans bedtime backwards from it.
- **Training:** swim/bike/run balance, time in HR zones, training load, VO₂ max and fitness trends over 30 days, 90 days or 1 year.
- **Food & weight:** weight logging with a trend line, calorie burn vs. intake for a chosen goal, and meal logging from a photo with calorie and macro estimates from Gemini.
- **Phone access:** viewable on my phone through Tailscale, with a QR code in the app.

All findings are computed from my own history and personal baselines, not generic norms. Anything the app calculates itself is labelled so it isn't mistaken for an official Garmin metric.

## Tech stack

Python · Streamlit · pandas · Altair · SQLite · Garmin Connect Personal API · Google Gemini API

## How it works

```
Garmin watch ──► Garmin Connect ──► sync.py ──► sleep.db (SQLite) ──► app.py (Streamlit)
                                                      ▲
                                    insights.py: sleep need, recovery, training balance
```

| File | Purpose |
|------|---------|
| `app.py` | The dashboard: what goes on each tab |
| `sync.py` | Pulls sleep, daily stats, HRV, VO₂ max, activities and weigh-ins into SQLite |
| `insights.py` | All the calculations, as plain functions you can call from a Python shell |
| `charts.py` / `ui.py` | Charts, theme, formatting |
| `schedule.py` | Parses a pasted class schedule |
| `food.py` | Meal estimates from photos via Gemini |
| `db.py` | SQLite read/write helpers |

## Running it

Requires Python 3.11+ and a [Garmin Connect Personal API](https://developer.garmin.com/) key.

```bash
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

set GARMIN_API_KEY=your-key     # macOS/Linux: export GARMIN_API_KEY=your-key
set GEMINI_API_KEY=your-key     # optional, only for meal photo estimates

python sync.py 365              # first run: fill in a year of history
streamlit run app.py
```

On Windows, double-click `Sleep Dashboard.bat` after setup.

## Privacy

Health data stays on my computer. `sleep.db` and personal CSVs are git-ignored, and API keys are read only from environment variables. `sample_sleep.csv` contains made-up example data.

## What I learned

<!-- TODO: 3–5 bullets in your own words, e.g.:
- Working with a rate-limited API (32-day range limits, 24-hour tokens)
- Designing a SQLite schema that handles missing days
- Turning raw metrics into a recommendation someone can act on
-->
