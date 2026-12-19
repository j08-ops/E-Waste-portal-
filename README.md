# ewaste-portal

A two-sided e-waste collection and payout portal written in C. Households schedule doorstep pickups and receive instant wallet payouts after approving the collector's weighed quote; collectors accept open jobs, weigh items on site, pay from their wallet, and complete handover.

## Requirements

- `gcc` and `make`
- `libsqlite3-dev`
- `libssl-dev` (OpenSSL 3.x for PBKDF2-HMAC-SHA256 and random tokens)
- `pkg-config`

On Ubuntu/Debian:

```bash
sudo apt-get update && sudo apt-get install -y build-essential libsqlite3-dev libssl-dev pkg-config
```

## Build and Run

```bash
make
EWASTE_DEV=1 ./ewaste-portal
```

By default the server runs in **safe/production mode** (fail-closed): it requires `EWASTE_ADMIN_PASS` (12+ chars) on first DB init, hides demo OTP codes, disables collector demo self-topup, and sets the `Secure` flag on session cookies. Pass `EWASTE_DEV=1` only for local development.

By default it binds to `127.0.0.1:8080`, uses `ewaste.db`, and serves static files from `public/`.

Configuration via environment variables or flags (`--port`, `--host`, `--db`, `--public`):

- `EWASTE_HOST` (default `127.0.0.1`)
- `EWASTE_PORT` (default `8080`)
- `EWASTE_DB` (default `ewaste.db`)
- `EWASTE_PUBLIC_DIR` (default `public`)
- `EWASTE_ADMIN_EMAIL` (default `admin@ewaste.local`; customizable on initial DB bootstrap)
- `EWASTE_ADMIN_PASS` (required with 12+ chars on initial boot unless `EWASTE_DEV=1`, which defaults to `Admin@12345!`)
- `EWASTE_DEV=1` (enables local dev mode: demo OTP codes in JSON/logs, collector demo self-topup, default admin password, and non-`Secure` cookies)
- `EWASTE_HTTPS=1` / `EWASTE_HTTPS=0` (explicitly force or disable the `Secure` cookie flag; defaults to `1` outside `EWASTE_DEV=1`)
- `EWASTE_PROD=1` (explicitly enforces production mode even if `EWASTE_DEV=1` is also set)
- `EWASTE_TRUST_PROXY=1` (reads `X-Real-IP` / `X-Forwarded-For` when requests arrive via loopback reverse proxy)

## Tests

```bash
make test
```

You can also build with AddressSanitizer and UndefinedBehaviorSanitizer:

```bash
make asan
./ewaste-portal-asan
```

## Project Layout

- `include/`, `src/`: HTTP/1.1 socket server, JSON parser, SQLite schema/queries, PBKDF2 auth & rate limiter, REST handlers
- `public/`: frontend for login/signup (`index.html`), households (`user.html`), collectors (`collector.html`), and admin (`admin.html`)
- `infra/`: sample Caddy, nginx, systemd unit, and SQLite backup script
- `tests/`: end-to-end API and security checks
