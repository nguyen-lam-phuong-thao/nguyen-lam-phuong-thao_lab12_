# Coffeeholic in `06-lab-complete`

This folder now contains the Hackathon project `Coffeeholic`, moved into the Day 12 `06-lab-complete` slot.

## Included project parts

- `app/`: FastAPI backend
- `data/`: local cafe dataset and feedback log
- `frontend/`: frontend assets
- `index.html`: static entry page
- `scripts/`: preprocessing and data sync scripts
- `tests/`: backend tests
- `spec/`: product spec and slides

## Main backend endpoints

- `GET /health`
- `GET /api/seed-cafes`
- `POST /api/recommend`
- `POST /api/feedback`

## Local backend run

```bash
cp .env.example .env
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend default URL:

```text
http://127.0.0.1:8000
```

## Local frontend run

Open a second terminal in this folder:

```bash
python -m http.server 5500
```

Then open:

```text
http://127.0.0.1:5500
```

## Docker run

```bash
docker compose up --build
```

## Environment variables

See `.env.example` for:

- `APP_NAME`
- `DATA_DIR`
- `SIMILARITY_THRESHOLD`
- `MAX_RESULTS`
- `SEED_COUNT`
- `ALLOWED_ORIGINS`
- `SUPABASE_URL`
- `SUPABASE_PUBLISHABLE_KEY`
- `SUPABASE_CAFES_TABLE`
- `SIGLIP_MODEL_NAME`
- `SIGLIP_DEVICE`

## Notes

- The runtime backend reads from local `data/cafes.json` by default.
- `torch` and `transformers` are still kept in `requirements.txt` because the preprocessing scripts depend on them.
- Cloud deploy files are adapted for this backend in `Dockerfile`, `render.yaml`, and `railway.toml`.
