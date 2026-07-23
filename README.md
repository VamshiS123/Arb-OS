# Arb-OS

**Automated prediction market arbitrage engine for Polymarket (Polygon PoS).**

Arb-OS finds **logical arbitrage** inside Polymarket — situations where order-book prices violate basic relationships between events — then executes hedged trades for risk-controlled profit after fees and gas.

---

## How it works

Unlike cross-exchange arb, Arb-OS stays entirely on Polymarket and exploits broken *logic*, not broken *venues*.

**Example**

| Market | Price |
|--------|-------|
| Fed cuts rates in **June 2026** | 60¢ |
| Fed cuts rates in **2026** | 55¢ |

June is a subset of 2026, so \(P(\text{June}) \le P(\text{2026})\). When that inequality fails, Arb-OS shorts the subset market and longs the parent market, locking in edge after fees and gas.

### Core strategies

- **Implication (monotonicity)** — If \(A \subseteq B\), then \(P(A) \le P(B)\). Violation → sell \(A\), buy \(B\).
- **Partition (normalization)** — Mutually exclusive, exhaustive outcomes must sum to \(1.0\). Violation → sell the overpriced basket.
- **Contradiction** — Mutually exclusive events cannot both be priced as likely winners at once.

---

## Architecture

Monorepo with five tiers:

| Tier | Component | Stack | Role |
|------|-----------|-------|------|
| 1 | `crates/ingestor` | Rust | Polymarket CLOB WebSocket feed, VWAP / liquidity normalization |
| 2 | `services/brain` | Python (FastAPI) | LLM-assisted relationship graph over markets (IBM watsonx.ai) |
| 3 | `crates/engine` | Rust | Fee-aware pricing & strategy signals |
| 4 | `crates/bot` | Rust | Order execution via `polymarket-client-sdk` |
| 5 | `frontend` | React / Vite / TypeScript | Dashboard, graph view, configuration UI |

Shared types live in `crates/core`. Local infra (Postgres + services) is wired through `docker-compose.yml`.

```text
Arb-OS/
├── crates/
│   ├── core/        # Domain types, constants
│   ├── ingestor/    # Market data
│   ├── engine/      # Strategies & signals
│   └── bot/         # Execution & API server
├── services/
│   └── brain/       # AI relationship discovery
├── frontend/        # Web dashboard
├── docker-compose.yml
├── Makefile
└── .env.example
```

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) & Docker Compose
- [Rust](https://rustup.rs/) (stable) — for local crate development
- [uv](https://github.com/astral-sh/uv) — Brain (Python 3.13+)
- Node.js 18+ (or Bun) — frontend
- Polymarket CLOB API credentials
- IBM watsonx.ai credentials (Brain)

---

## Quick start

### 1. Configure environment

```bash
cp .env.example .env
```

Fill in at least:

- `POLYMARKET_API_KEY`, `PASSPHRASE`, `SECRET`
- `WATSONX_APIKEY`, `WATSONX_PROJECT_ID`
- `DATABASE_URL` (defaults match Compose)

### 2. Run the stack

```bash
make build    # build images & start
make ps       # health / status
make logs     # follow all logs
```

Or:

```bash
docker compose up -d --build
```

| Service | URL |
|---------|-----|
| Brain API | http://localhost:8000 |
| Frontend | http://localhost:5173 |
| Postgres | `localhost:5432` (`arbos` / user `postgres`) |

### 3. Useful Make targets

```bash
make help          # list commands
make logs S=brain  # one service
make test          # Rust + Brain tests
make down          # stop stack
make clean         # stop + wipe volumes
```

---

## Local development

### Rust crates

```bash
cargo test
cargo run -p ingestor
cargo run -p engine
cargo run -p bot
```

### Brain (Python)

```bash
cd services/brain
uv sync
uv run uvicorn main:app --reload --port 8000
uv run pytest tests/ -v
```

### Frontend

```bash
cd frontend
npm install   # or: bun install
npm run dev
```

Set `VITE_API_URL` to the Brain URL (default `http://localhost:8000`).

---

## Trading setup (live)

Before enabling live execution:

1. Create a Polygon wallet; fund with MATIC (gas) and USDC (collateral).
2. Approve the CTF Exchange for your USDC (`setApprovalForAll`).
3. Put CLOB credentials in `.env`.
4. Run tests (`make test`), then start Compose and monitor logs closely.

**Operational notes**

- Prefer **Fill-or-Kill (FOK)** over GTC to avoid unhedged partial fills.
- Model taker fees and gas with safety margin before emitting signals.
- Cap market horizon to limit capital lockup from slow oracle resolution.
- Respect API rate limits on Polymarket HTTP endpoints.

---

## Documentation

| Doc | Purpose |
|-----|---------|
| [PROJECT.md](./PROJECT.md) | Deep design, math, ops playbooks |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Branching, commits, PR workflow |
| [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) | Community standards |

Polymarket API reference: [docs.polymarket.com](https://docs.polymarket.com)

---

## Contributing

Use branches named `type/scope/description` (e.g. `feat/ingestor/vwap-calculator`). Scopes: `engine`, `ingestor`, `bot`, `brain`, `web`, `infra`. Open PRs against `main`; see [CONTRIBUTING.md](./CONTRIBUTING.md).

Install hooks once:

```bash
pre-commit install
```

---

## License

[MIT](./LICENSE)
