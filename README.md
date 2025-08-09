
# Your FPL Hub (Starter Kit)

A minimal, hackable Fantasy Premier League helper with:
- **Projection engine** using Opta-like per-90 rates + minutes + fixtures.
- **ILP optimizer** for best 15-man squad under budget & constraints.
- **Transfer planner** (greedy baseline) and **chip suggestions** heuristics.
- **Streamlit UI** stub.

## Quick start
```bash
pip install -r requirements.txt
streamlit run app_streamlit.py
```
The demo uses mock data. To connect real data:
- Implement Opta + FPL API pulls in `fplhub/ingest.py`.
- Feed xG/xA/defensive metrics per 90 and expected minutes.
- Extend `Projector` if you want bookie odds, BPS modeling, rotation, injuries.

## Files
- `fplhub/ingest.py` – replace stubs with real data.
- `fplhub/models.py` – projections from rates -> points.
- `fplhub/optimizer.py` – ILP squad selection.
- `fplhub/simulator.py` – transfer & chips.
- `app_streamlit.py` – Streamlit UI.

## Notes
- This is a baseline. Improve with Bayesian updating, price-change model, EO (effective ownership), and chip simulators across fixture calendars.
- For production: schedule nightly ETL, persist a feature store, add auth, and log model backtests.


## Mobile (iPhone) usage

### Option A — Same Wi‑Fi (quickest)
1. On your laptop: `./mobile_run.sh`
2. Finn laptopens IP (macOS: `ipconfig getifaddr en0`).
3. På iPhone (samme Wi‑Fi), åpne: `http://<laptop-ip>:8501`
4. Del → *Legg til på Hjem-skjerm* for app-opplevelse.

### Option B — Docker
```bash
docker build -t your-fpl-hub .
docker run --rm -p 8501:8501 your-fpl-hub
```
Gå til `http://<maskin-ip>:8501` på iPhone.

### Option C — PaaS
Bruk `Dockerfile` eller `Procfile` på plattform som Render/Heroku/Fly:
- `web: streamlit run app_streamlit.py --server.address=0.0.0.0 --server.port=$PORT`

### Optional lightweight API
Kjør:
```bash
uvicorn api:app --host 0.0.0.0 --port 8000
```
Hent JSON på `/projections?horizon=6` fra mobil/JS for en egen lettvekts-frontend.
