# Boston Flu Outlook

**Website**: https://codemateo15-boston-flu-outlook.share.connect.posit.cloud/

Neighborhood flu forecasts for Boston, 1–4 weeks ahead, from the graph neural
network in the GNN-Influenza-Boston project, with Chicago alongside as a second city.
Built in Shiny for Python for the Boston Public Health Commission. The graph model is
shown beside an LSTM, Cola-GNN, ARIMA, and "Average", the four models' quantiles
averaged (the way CDC's forecasting hubs combine teams), all scored against
"same as last week".

**Experimental research forecasts. Not an official BPHC product.**

## What's in it

| Tab | What it answers |
|---|---|
| This week | Where is flu-like illness heading? A map you can play forward week by week, a ranked list, and a citywide line with forecast ranges |
| Neighborhood | One neighborhood's next four weeks, with a model toggle, and this season against every season since 2017 or only the seasons the model trained on |
| What's driving it | Why the graph model forecasts what it does: a waterfall from a usual week at this time of year to the forecast (this week's reading, recent and earlier weeks, weather, the calendar, neighbors), a map of how much each other neighborhood spills over, every neighborhood side by side, and the drivers week by week this season |
| Severity | How bad is this season? CDC's severity formula (moving epidemic method intensity thresholds with the mem R package's settings, as in the paper; Biggerstaff et al. 2018) worked through with Boston's numbers, the same lines that set every week's Low to Very high level across the app, every season's peak against the lines, the forecast's chance of crossing each one, each neighborhood against lines drawn from its own history (this season, and every season as a grid), and the past seasons this one most resembles |
| All neighborhoods | All 14 at once, sorted by how fast each is forecast to rise |
| Track record | Would these forecasts have worked in past seasons, and are the 95% ranges honest? Plus the live 2026-27 scorecard |
| Chicago | The same pipeline on Chicago's ZIP-level data, and both cities against their own typical peak |
| Forecast table | (Analyst view) every number, filterable |
| How it works | The neighborhood network, how long each model takes to run, data sources, caveats, and CSV / FluSight downloads |

The "I am viewing as" selector has three audiences. **Public** (the default) is
plain language for anyone checking on flu near them, without the Recommendations
tab. **Health department** adds Recommendations, the suggested actions for staff.
**Analyst** adds the scores behind each verdict and the full forecast table.

## Run locally

```bash
cd ~/Developer/boston-flu-outlook
/Library/Frameworks/Python.framework/Versions/3.12/bin/python3.12 -m venv --clear .venv   # first time only
.venv/bin/pip install -r requirements.txt     # first time only
.venv/bin/shiny run --reload --launch-browser app.py
```

It opens at http://127.0.0.1:8000. Run every command from this folder: the app
reads `data/` and `www/` next to `app.py`. If port 8000 is taken, add `--port 8050`.

Build `.venv` with a single Python and always use the `.venv/bin/...` commands. If
you have Anaconda too, a bare `python3.12` may resolve to Anaconda's copy, and
re-running `venv` with it over an existing `.venv` mixes the two interpreters (the
app then crashes on start in `ctypes`). `--clear` rebuilds from scratch, so the
first line is safe to re-run.

## Weekly update

Drop the new BPHC CSVs into `~/GNN-Influenza-Boston/Data/BPHC Flu Data/`, then
from this folder:

```bash
.venv/bin/python weekly_update.py                         # Boston
.venv/bin/python weekly_update.py --city chicago          # Chicago (CDPH posts Fridays)
.venv/bin/python weekly_update.py --city boston chicago --commit --push
```

It refreshes the weather (and downloads Chicago's data), exports, forecasts from
the saved models, explains, scores and publishes: the steps below. A city whose
newest week is already forecast is skipped. It commits or pushes only when asked,
and saves its output to `logs/`. Boston takes about 5 minutes, Chicago about 10.

Each run also rewrites `DATA_STATUS.md`: the newest week each source has (the BPHC
CSVs on disk; the Chicago portal, checked live), the newest forecast, and what the
app shows. `.venv/bin/python weekly_update.py --status` refreshes it without
running anything else, so you can see whether there's a new week before you start.

The steps it runs, by hand: the app only reads `data/`. Each week, in `areaFluForecast`, the live forecast
loads the models trained once at the season start (nothing is retrained), then
explains the graph model's forecast (only the new week is computed; earlier
weeks are reused):

```bash
python scripts/live_forecast.py run --city boston --models-dir live/models/2026_27/boston
python scripts/live_forecast.py explain --city boston --models-dir live/models/2026_27/boston
```

then, here:

```bash
python publish.py          # copies the newest archived forecast per city into data/
```

`explain` writes `drivers.csv` beside the archived forecast, and `publish.py`
copies it for the What's driving it tab. The tab is left out when a forecast
has no `drivers.csv` (one made by retraining, whose weights were not saved).

`live_forecast.py` times every model as it runs and saves `runtime.csv` in each
archived forecast; `publish.py` gathers them into `data/<city>/runtimes.csv` for
the How it works tab.

then commit `data/` and push; Connect Cloud redeploys from the repo. A forecast made
with smoke-test settings carries `"quick": true` in its metadata, and the app shows
a "preview numbers" banner on every page.

## Offline copy (one HTML file)

```bash
.venv/bin/python export_html.py --out boston_flu_outlook.html    # from data/, both cities
```

writes the whole site as a single HTML file that opens from disk with no server and
no network: every view the app computes on request is rendered ahead of time
through the same layout (`build_tabs`), and a short page script shows the one the
controls ask for.

BPHC makes the same file from its own weekly forecast with
`BPHC/code/make_site.py` in the research repo, which uses a copy of `app.py`,
`core/`, `www/` and `export_html.py`. After changing any of those, refresh the copy:

```bash
.venv/bin/python vendor_bphc.py      # -> ~/GNN-Influenza-Boston/BPHC/code/outlook/
```

## Deploying (Posit Connect Cloud)

Connect Cloud deploys straight from this GitHub repository. New content → Shiny →
pick the repo, branch `main`, primary file `app.py`. It reads `requirements.txt`
and `.python-version` (3.12).

## Data

- Boston: [Boston Public Health Commission public influenza dashboard](https://www.boston.gov/government/cabinets/boston-public-health-commission/influenza-flu-dashboard) (weekly ED
  visits for influenza-like illness per 100,000, by neighborhood).
- Chicago: Chicago Department of Public Health, "Influenza Risk Level by ZIP Code",
  [City of Chicago Data Portal](https://data.cityofchicago.org/d/8vvr-jv2g).
- Boundaries: City of Boston official neighborhoods; City of Chicago ZIP code boundaries.
- Weather (a model input): Open-Meteo.com (CC BY 4.0).

The repository holds only these public numbers and our forecasts of them: no model
code, no weights.
