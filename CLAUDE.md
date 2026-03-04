# CLAUDE.md — eBay Flask Proxy

## Project Overview

This is a **Flask REST API proxy** for the eBay Commerce API. It exposes simplified HTTP endpoints for product search, item detail retrieval, category suggestions, and eBay listing analysis (via web scraping). It is deployed on Heroku using Gunicorn.

---

## Repository Structure

```
app-ebay-flask-proxy/
├── app.py              # Main Flask application — all routes and business logic
├── config.py           # Config class with all settings, loaded from env vars
├── openapi.json        # Swagger 2.0 specification skeleton (paths are empty)
├── Procfile            # Heroku process file: `web: gunicorn app:app`
├── requirements.txt    # Python dependencies (pinned versions)
└── .gitignore          # Excludes .env, __pycache__, venv, etc.
```

### Missing Modules (App Will Not Start As-Is)

`app.py` imports from packages that **do not exist** in the repository:

```python
from app.config import Config                  # → should be: from config import Config
from app.services.ebay_service import EbayService
from app.utils.error_handlers import (
    EbayApiError, ValidationError,
    handle_ebay_api_error, handle_validation_error,
    handle_not_found, handle_server_error
)
```

These modules need to be created before the app can run:
- `app/` package (directory + `__init__.py`)
- `app/config.py` — or fix import to `from config import Config`
- `app/services/ebay_service.py` — `EbayService` class
- `app/utils/error_handlers.py` — custom exceptions and handlers

Until these exist, the application will fail at import time with `ModuleNotFoundError`.

---

## API Endpoints

All routes are defined in `app.py` with inline Flasgger/Swagger docstrings.

| Method | Path              | Rate Limit     | Required Params    | Description                         |
|--------|-------------------|----------------|--------------------|-------------------------------------|
| GET    | `/search`         | 30/min         | `q` (query string) | Search eBay products                |
| GET    | `/item`           | 30/min         | `id` (item ID)     | Get details for a specific item     |
| GET    | `/category`       | 30/min         | `q` (query string) | Suggest eBay categories             |
| POST   | `/analyze-listing`| 20/min         | `url` in JSON body | Scrape and analyze an eBay listing  |

Global rate limit: **100 requests/minute** per IP (from `Config.RATE_LIMIT`).

### `/analyze-listing` Behavior

- Sends a GET request to the provided URL with a `Mozilla/5.0` User-Agent
- Parses HTML with BeautifulSoup
- Extracts: `h1` as title, `#desc_div` or `#viTabs_0_is` as description
- Returns title, top 20 alphabetically-sorted keywords (3+ letter words), and first 250 chars of description

---

## Configuration (`config.py`)

All settings live in the `Config` class, populated from environment variables via `python-dotenv`.

| Setting              | Env Var              | Default                  | Description                         |
|----------------------|----------------------|--------------------------|-------------------------------------|
| `DEBUG`              | —                    | `False`                  | Flask debug mode                    |
| `PORT`               | `PORT`               | `5000`                   | Server port                         |
| `EBAY_APP_ID`        | `EBAY_APP_ID`        | None (required)          | eBay OAuth Client ID                |
| `EBAY_CLIENT_SECRET` | `EBAY_CLIENT_SECRET` | None (required)          | eBay OAuth Client Secret            |
| `DEFAULT_SEARCH_LIMIT`| —                   | `5`                      | Default results per search request  |
| `TOKEN_EXPIRY_BUFFER`| —                    | `300` (5 min)            | Seconds to subtract from token TTL  |
| `RATE_LIMIT`         | —                    | `'100 per minute'`       | Global Flask-Limiter rate limit     |
| `CORS_ORIGINS`       | —                    | `['*']`                  | Allowed CORS origins                |

**Required `.env` file** (not committed — see `.gitignore`):

```env
EBAY_APP_ID=your_ebay_app_id
EBAY_CLIENT_SECRET=your_ebay_client_secret
PORT=5000
```

---

## eBay OAuth Token Management

`get_ebay_token()` in `app.py` implements a module-level token cache:

- Uses eBay OAuth2 `client_credentials` flow with Basic Auth
- Scope: `https://api.ebay.com/oauth/api_scope`
- Token is cached in global `access_token` + `token_expiry` variables
- Re-fetched when expired (with 5-minute safety buffer via `TOKEN_EXPIRY_BUFFER`)
- On failure: logs error, raises generic `Exception`

Note: this is currently implemented twice — once as a standalone function in `app.py` and once expected inside `EbayService`. The standalone function in `app.py` is not called by the routes (routes use `ebay_service.*`).

---

## Dependencies (`requirements.txt`)

| Package          | Version | Purpose                                  |
|------------------|---------|------------------------------------------|
| flask            | 2.3.3   | Web framework                            |
| flask-cors       | 4.0.0   | Cross-origin resource sharing            |
| python-dotenv    | 1.0.0   | Load `.env` files                        |
| requests         | 2.31.0  | HTTP client for eBay API calls           |
| flasgger         | 0.9.5   | Swagger UI / OpenAPI docs at `/apidocs/` |
| gunicorn         | 21.2.0  | Production WSGI server                   |
| beautifulsoup4   | 4.12.2  | HTML parsing for listing analysis        |
| flask-limiter    | 3.5.0   | Per-IP rate limiting                     |

---

## Development Setup

```bash
# 1. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create .env with required credentials
cp .env.example .env   # (file does not exist yet — create manually)
# Edit .env with EBAY_APP_ID and EBAY_CLIENT_SECRET

# 4. Create the missing modules (app won't start without them)
# See "Missing Modules" section above

# 5. Run locally
python app.py
# or
flask run
```

---

## Deployment (Heroku)

```bash
# Procfile instructs Heroku to run:
web: gunicorn app:app

# Set environment variables on Heroku
heroku config:set EBAY_APP_ID=...
heroku config:set EBAY_CLIENT_SECRET=...
```

The `app` alias at the bottom of `app.py` (`your_application = app`) exists for Gunicorn compatibility but is not used by the Procfile — Gunicorn targets `app:app` directly.

---

## Error Handling Pattern

Routes follow this consistent pattern:

```python
try:
    # validate input
    if not param:
        raise ValidationError('message')
    # delegate to service
    result = ebay_service.do_something(...)
    return jsonify(result)
except ValidationError as e:
    return handle_validation_error(e)
except EbayApiError as e:
    return handle_ebay_api_error(e)
except Exception as e:
    app.logger.error(f'Error: {str(e)}')
    return handle_server_error(e)
```

All handler functions are expected to return `(jsonify(...), status_code)` tuples. The `404` and `500` Flask error handlers are registered at the bottom of `app.py`.

---

## Swagger / API Docs

- Flasgger reads docstrings from route functions for inline spec
- `openapi.json` is loaded as the base template — currently has empty `paths: {}`
- Swagger UI is available at `http://localhost:5000/apidocs/` when running

---

## Known Issues and Technical Debt

1. **App cannot start** — imports reference `app.config`, `app.services.ebay_service`, and `app.utils.error_handlers` which don't exist as a package.
2. **No tests** — no test files, no test framework configured.
3. **No CI/CD** — no GitHub Actions, no automated pipeline.
4. **No README** — no setup or usage documentation.
5. **Duplicate token logic** — `get_ebay_token()` in `app.py` is never called; token logic expected inside `EbayService`.
6. **CORS is open** — `CORS_ORIGINS = ['*']` — restrict for production.
7. **No input validation** beyond presence checks — query params are not sanitized.
8. **`openapi.json` paths are empty** — Swagger UI will show no endpoints from the spec.
9. **No logging configuration** — only `app.logger.error()` calls with no handler setup.
10. **`your_application = app` alias** — unused, can be removed.

---

## Conventions for AI Assistants

- **Do not break the route signatures** — keep `GET /search`, `GET /item`, `GET /category`, `POST /analyze-listing` as-is.
- **Config must come from `Config` class** — never hardcode credentials or URLs in route handlers.
- **Error responses must be consistent** — always use the `handle_*` functions from `error_handlers`.
- **Rate limits are per-route** — do not remove `@limiter.limit(...)` decorators.
- **Environment variables are secret** — never commit `.env` files; they are in `.gitignore`.
- **When creating missing modules**, follow the import paths already used in `app.py`:
  - `app/config.py` — move or re-export `Config` from root `config.py`
  - `app/services/ebay_service.py` — `EbayService` class with `search_products()`, `get_item_details()`, `suggest_category()` methods
  - `app/utils/error_handlers.py` — `EbayApiError`, `ValidationError` exception classes and `handle_*` functions
- **Tests go in a `tests/` directory** using `pytest`.
- **Do not add new dependencies** without updating `requirements.txt` with pinned versions.
