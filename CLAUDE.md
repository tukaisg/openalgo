# CLAUDE.md — OpenAlgo Codebase Guide

This file provides AI assistants with a comprehensive map of the OpenAlgo codebase: its structure, conventions, development workflows, and important rules to follow when working in this repository.

---

## Project Overview

**OpenAlgo** is a production-ready algorithmic trading platform built with Flask that provides a unified REST API for 28+ Indian stock brokers. It supports order management, real-time market data, options analytics, paper trading (Analyzer mode), webhooks from TradingView/ChartInk, Python strategy hosting, Telegram alerts, and an MCP integration for AI-driven trading.

- **License:** AGPL v3.0
- **Python:** 3.12+
- **Primary language:** Python (Flask backend) + Jinja2 templates + TailwindCSS frontend
- **Docs:** https://docs.openalgo.in

---

## Repository Structure

```
openalgo/
├── app.py                    # Flask app factory and entry point
├── blueprints/               # Flask UI route handlers (20+ modules)
├── restx_api/                # REST API endpoints via Flask-RESTX (45+ endpoints)
├── broker/                   # Broker plugin modules (28 brokers)
├── database/                 # Database models and access layer (20+ modules)
├── services/                 # Business logic / service layer (45+ modules)
├── templates/                # Jinja2 HTML templates (50+ files)
├── static/                   # Compiled static assets (CSS, JS, images)
├── src/css/                  # Source TailwindCSS files (compile before running)
├── utils/                    # Shared utility functions (19 modules)
├── websocket_proxy/          # WebSocket/ZMQ streaming server
├── sandbox/                  # Analyzer / paper trading mode
├── strategies/               # User-uploaded Python trading strategies
├── test/                     # Test suite (50+ test files)
├── mcp/                      # Model Context Protocol integration
├── collections/              # Request collections (Postman-style)
├── data/                     # Data processing utilities
├── docs/                     # Additional documentation
├── db/                       # SQLite database files (runtime, gitignored)
├── log/                      # Application log files (runtime, gitignored)
├── keys/                     # SSL/TLS certificates
├── .sample.env               # Environment variable template (225+ vars)
├── pyproject.toml            # Python project config and dependencies
├── requirements.txt          # Pinned Python dependencies
├── package.json              # Node.js deps (TailwindCSS build pipeline)
├── tailwind.config.mjs       # TailwindCSS + DaisyUI configuration
├── postcss.config.mjs        # PostCSS configuration
├── Dockerfile                # Multi-stage Docker build
├── docker-compose.yaml       # Docker Compose configuration
└── start.sh                  # Startup script (local + Railway/cloud)
```

---

## Technology Stack

### Backend
| Technology | Version | Purpose |
|---|---|---|
| Python | 3.12+ | Primary language |
| Flask | 3.0+ | Web framework |
| Flask-RESTX | 1.3.0 | REST API + auto Swagger docs |
| Flask-SocketIO | 5.3.6 | Real-time WebSocket (Socket.IO) |
| Flask-Login | 0.6.3 | User session management |
| Flask-WTF | 1.2.1 | CSRF protection and form validation |
| Flask-Limiter | 3.7.0 | Rate limiting |
| Flask-CORS | 6.0.0 | CORS headers |
| SQLAlchemy | 2.0+ | ORM |
| APScheduler | 3.11.0 | Background task scheduling |
| httpx | 0.28.1 | Async-capable HTTP client (HTTP/2) |
| pyzmq | 27.1.0 | ZeroMQ message bus |
| websockets | 15.0.1 | WebSocket client/server |

### Security
| Library | Purpose |
|---|---|
| argon2-cffi | Password hashing (Argon2) |
| cryptography | Fernet token encryption |
| PyJWT | JWT tokens |
| pyotp | TOTP 2FA |

### Data / Trading
| Library | Purpose |
|---|---|
| pandas | Data manipulation |
| numpy | Numerical computing |
| py_vollib | Options Greeks |
| plotly | Interactive charts |

### Frontend
| Technology | Purpose |
|---|---|
| Jinja2 | Server-side HTML templating |
| TailwindCSS 4.1 | Utility CSS framework |
| DaisyUI 5.1 | Component library (30+ themes) |
| Chart.js 4.5.1 | Canvas-based data charts |

---

## Development Workflow

### Initial Setup

```bash
# 1. Copy environment template
cp .sample.env .env
# Edit .env with your broker credentials and secret keys

# 2. Install Python dependencies (recommended: UV)
uv sync
# or: pip install -r requirements.txt

# 3. Install Node.js dependencies (for CSS build pipeline)
npm install
```

### Running the Development Server

Two terminals are required:

**Terminal 1 — CSS watcher:**
```bash
npm run dev        # watch mode (auto-recompiles on file change)
# or
npm run build:css  # one-time production build (minified)
```

**Terminal 2 — Flask server:**
```bash
python app.py
# Server starts at http://127.0.0.1:5000
```

> **Important:** Always compile CSS before running. The `static/` CSS files are the compiled output; edit `src/css/` sources and let TailwindCSS compile them.

### First-Time Application Setup

1. Navigate to `http://127.0.0.1:5000/setup` to create the admin user.
2. Login at `/auth/login`.
3. Go to **Settings → Broker Setup** to configure your broker.

### Production Deployment

```bash
# Gunicorn (must use -w 1 for WebSocket/SocketIO compatibility)
gunicorn --worker-class eventlet -w 1 app:app

# Docker
docker compose up -d
```

### Running Tests

```bash
# Run a specific test file
python -m pytest test/test_broker.py -v

# Run all tests
python -m pytest test/ -v
```

---

## Architecture Patterns

### Layered Architecture

```
HTTP Request
    ↓
blueprints/         ← UI route handlers (Jinja2 pages)
restx_api/          ← REST API endpoints (JSON responses)
    ↓
services/           ← Business logic, broker dispatch
    ↓
database/           ← SQLAlchemy models, DB queries
    ↓
broker/<name>/      ← Broker-specific API adapters
    ↓
External Broker API
```

### Broker Plugin System

Each broker lives under `broker/<name>/` with a standardised layout:

```
broker/zerodha/
├── api/            # REST interactions with the broker's API
├── database/       # Symbol master contract loading
├── mapping/        # Format conversion (OpenAlgo ↔ Broker)
├── streaming/      # WebSocket/live data adapter
└── plugin.json     # Broker metadata
```

Adding a new broker = creating this directory structure and registering the broker name in `.env` (`VALID_BROKERS`).

### Multi-Database Architecture

Four separate SQLite databases for isolation:

| Database | Default path | Purpose |
|---|---|---|
| Main | `db/openalgo.db` | Users, API keys, broker tokens, symbols |
| Logs | `db/logs.db` | API traffic logs, 404 errors |
| Latency | `db/latency.db` | Order execution performance |
| Sandbox | `db/sandbox.db` | Analyzer/paper trading state |

Database modules follow the pattern `database/<domain>_db.py` and expose `init_db()`, model classes, and session-scoped query functions.

### WebSocket / Real-Time Architecture

- Unified WebSocket proxy runs on port **8765**
- ZeroMQ (port **5555**) acts as internal message bus between Flask and the proxy
- Socket.IO used for browser ↔ Flask communication
- Connection pooling: configurable max connections (`MAX_WEBSOCKET_CONNECTIONS`)
- Symbol limit per connection: `MAX_SYMBOLS_PER_WEBSOCKET` (default 1000)

---

## API Reference

**Base path:** `/api/v1/`
**Swagger UI:** `/api/docs`
**ReDoc:** `/api/redoc`

### Key Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/placeorder` | Place a single order |
| POST | `/placesmartorder` | Position-sized smart order |
| PUT | `/modifyorder` | Modify existing order |
| DELETE | `/cancelorder` | Cancel an order |
| POST | `/cancelallorder` | Cancel all open orders |
| POST | `/closeposition` | Close an open position |
| POST | `/basketorder` | Place multiple orders at once |
| POST | `/splitorder` | Auto-split large orders |
| GET | `/orderbook` | Order history |
| GET | `/tradebook` | Executed trades |
| GET | `/positionbook` | Open positions |
| GET | `/holdings` | Demat holdings |
| GET | `/funds` | Account balance / margin |
| GET | `/quotes` | Real-time quote (single symbol) |
| GET | `/multiquotes` | Real-time quotes (multiple) |
| GET | `/history` | Historical OHLC data |
| GET | `/depth` | Market depth (Level 5) |
| GET | `/optionchain` | Option chain data |
| GET | `/optiongreeks` | Options Greeks calculator |
| GET | `/symbol` | Symbol lookup |
| GET | `/search` | Advanced symbol search |
| GET | `/ping` | Health check |

All API endpoints require an `apikey` parameter (the user's OpenAlgo API key).

---

## Security Architecture

### Secrets Management

- **`APP_KEY`** — Flask secret key (32-byte hex string). Rotate to invalidate all sessions.
- **`API_KEY_PEPPER`** — Used in Argon2 hashing of API keys (32+ characters). Changing it invalidates all existing keys.

Never commit `.env` or any file containing actual secrets.

### Security Layers

| Layer | Implementation |
|---|---|
| Password hashing | Argon2 (argon2-cffi) with pepper |
| Broker token storage | Fernet symmetric encryption |
| CSRF | Flask-WTF token validation |
| Rate limiting | Flask-Limiter (per endpoint) |
| Session cookies | HTTPOnly, SameSite=Lax, Secure (production) |
| Session expiry | Daily at configurable IST time (default 03:00 AM) |
| CORS | Flask-CORS, configurable origins |
| CSP | Content-Security-Policy headers |
| SQL injection | SQLAlchemy ORM (parameterised queries) |
| IP blocking | Manual ban list via `/security` dashboard |

### Rate Limits (defaults)

| Endpoint type | Limit |
|---|---|
| Login | 5/min, 25/hour |
| API endpoints | 50/second |
| Order endpoints | 10/second |
| Webhook endpoints | 100/minute |

---

## Naming & Code Conventions

### Python

- **Modules / files:** `snake_case.py`
- **Classes:** `PascalCase`
- **Functions and variables:** `snake_case`
- **Constants:** `UPPER_SNAKE_CASE`
- **Broker names:** lowercase snake_case (e.g., `zerodha`, `angel`, `fyers`)

### File Organization

| Area | Pattern | Example |
|---|---|---|
| UI routes | `blueprints/<feature>.py` | `blueprints/orders.py` |
| API endpoints | `restx_api/<action>.py` | `restx_api/place_order.py` |
| Service logic | `services/<action>_service.py` | `services/place_order_service.py` |
| Database modules | `database/<domain>_db.py` | `database/auth_db.py` |
| Broker API | `broker/<name>/api/<module>.py` | `broker/zerodha/api/order.py` |
| Templates | `templates/<blueprint>/<page>.html` | `templates/orders/orderbook.html` |

### Blueprint Pattern

```python
from flask import Blueprint

bp = Blueprint('feature', __name__)

@bp.route('/path')
def handler():
    ...
```

### Database Module Pattern

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Session

engine = create_engine(DATABASE_URL)

class Base(DeclarativeBase):
    pass

class MyModel(Base):
    __tablename__ = 'my_table'
    ...

def init_db():
    Base.metadata.create_all(engine)
```

---

## Environment Configuration

Copy `.sample.env` to `.env` and fill in values. Key variables:

### Required

```dotenv
APP_KEY=<32-byte hex string>          # Flask secret key
API_KEY_PEPPER=<32+ char string>      # API key hashing pepper

DATABASE_URL=sqlite:///db/openalgo.db
LATENCY_DATABASE_URL=sqlite:///db/latency.db
LOGS_DATABASE_URL=sqlite:///db/logs.db
SANDBOX_DATABASE_URL=sqlite:///db/sandbox.db

VALID_BROKERS=zerodha,angel,...       # Comma-separated enabled brokers
```

### Flask

```dotenv
FLASK_HOST_IP=127.0.0.1              # Use 0.0.0.0 for Docker/external access
FLASK_PORT=5000
FLASK_DEBUG=False                    # Never True in production
FLASK_ENV=development                # development | production
```

### WebSocket / ZMQ

```dotenv
WEBSOCKET_HOST=127.0.0.1
WEBSOCKET_PORT=8765
WEBSOCKET_URL=ws://127.0.0.1:8765
ZMQ_HOST=127.0.0.1
ZMQ_PORT=5555
MAX_SYMBOLS_PER_WEBSOCKET=1000
MAX_WEBSOCKET_CONNECTIONS=3
```

### Session

```dotenv
SESSION_EXPIRY_TIME=03:00            # IST time for daily session expiry
SESSION_COOKIE_NAME=openalgo_session
```

### Security toggles

```dotenv
CORS_ENABLED=TRUE
CORS_ALLOWED_ORIGINS=http://localhost:5000
CSRF_ENABLED=TRUE
CSP_ENABLED=TRUE
```

---

## Important Rules for AI Assistants

1. **Never commit `.env`** or any file containing real credentials, API keys, or secrets.

2. **CSS is compiled** — do not edit files in `static/css/` directly. Edit `src/css/` sources and run `npm run build:css` to regenerate the static output.

3. **Single Gunicorn worker** — the app uses Flask-SocketIO and must be deployed with `-w 1`. Multi-worker setups will break WebSocket connections.

4. **SQLAlchemy ORM only** — never use raw SQL strings. Always use the ORM or parameterised queries to prevent SQL injection.

5. **Broker plugin isolation** — broker-specific logic must live inside `broker/<name>/`. Keep broker code out of services/ and database/.

6. **Database module exports** — each `database/*.py` module must expose `init_db()` and be called during app startup. The app factory in `app.py` initialises all databases.

7. **Rate limits** — all new API endpoints must be decorated with the appropriate `@limiter.limit(...)` decorator from Flask-Limiter.

8. **CSRF protection** — all state-changing UI routes (POST/PUT/DELETE from browser forms) must include CSRF token validation via Flask-WTF.

9. **Session security** — do not change cookie settings (`HTTPOnly`, `SameSite`) without understanding the security implications. Session expiry resets daily at the IST time configured in `.env`.

10. **Test files** — new broker integrations must include corresponding tests in `test/`. Name test files `test_<feature>.py`.

11. **WebSocket architecture** — do not bypass the ZMQ message bus. All live data must flow through the WebSocket proxy at port 8765 via ZeroMQ.

12. **Encryption** — broker auth tokens are Fernet-encrypted at rest. Never log or expose decrypted tokens.

---

## Common Tasks

### Add a New Broker

1. Create `broker/<name>/` with subdirectories: `api/`, `database/`, `mapping/`, `streaming/`
2. Add `broker/<name>/plugin.json` with broker metadata
3. Implement the standard API interface (see existing broker like `zerodha` for reference)
4. Register the broker name in `.env` → `VALID_BROKERS`
5. Add symbol master loading in the database layer
6. Write tests in `test/test_<name>_broker.py`

### Add a New REST API Endpoint

1. Create `restx_api/<action>.py` defining a Flask-RESTX `Resource`
2. Register the resource in the API namespace (see `restx_api/__init__.py`)
3. Add corresponding business logic in `services/<action>_service.py`
4. Apply `@limiter.limit(...)` with an appropriate rate limit
5. Add Swagger documentation via Flask-RESTX model decorators

### Add a New UI Page

1. Create `blueprints/<feature>.py` with a Flask `Blueprint`
2. Register the blueprint in `app.py`
3. Create template at `templates/<feature>/<page>.html` extending `base.html`
4. Add navigation link in the sidebar template if needed

### Regenerate CSS After Template Changes

```bash
npm run build:css   # production (minified)
npm run dev         # development watch mode
```

---

## Docker Deployment

```bash
# Build and start
docker compose up -d --build

# View logs
docker compose logs -f

# Stop
docker compose down
```

The Docker setup:
- Uses Python 3.12-slim base image
- Installs dependencies with UV for fast builds
- Runs as non-root `appuser`
- Sets IST timezone
- Exposes ports 5000 (Flask) and 8765 (WebSocket)
- Persists data via named volumes: `db`, `logs`, `strategies`, `keys`
- Mounts `.env` read-only

---

## External Integrations

| Integration | Entry point |
|---|---|
| TradingView webhooks | `POST /api/v1/placeorder` or ChartInk webhook endpoints |
| Telegram bot | `POST /api/v1/telegram` |
| Claude Desktop (MCP) | `mcp/` directory, MCP server config |
| ChartInk scanner | Dedicated webhook blueprint |
| Amibroker / Excel | Standard REST API |

---

## References

- Official Documentation: https://docs.openalgo.in
- API Reference: https://docs.openalgo.in/api-documentation/v1
- Symbol Format Guide: https://docs.openalgo.in/symbol-format
- Installation Guide: https://docs.openalgo.in/installation-guidelines/getting-started
- GitHub Issues / Contributions: See `CONTRIBUTING.md`
