<div align="center">

# 🔐 Central

**Home-grown OIDC/OAuth2 authorization server in Go.**

[![Go](https://img.shields.io/badge/Go-1.21-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

![demo](https://github.com/m3rashid/central/assets/64685317/7ae7ce50-45a7-485f-8b01-61a0f83d35dd)

</div>

---

## ✨ What it does

Google-style delegated login POC: register an app to get `client_id`/`client_secret`, run an authorization-code flow, consent screen, and callback. Built to learn OIDC/OAuth2, scopes, and permissions.

## 🧩 Services

- **`auth/`** — authorization server (Fiber + Templ + Postgres + Redis): `/init`, `/login`, `/register`, `/select-user`, `/consent`, `/handle-consent`, `/discover`
- **`campaigns/`** — sample resource server ("contacts") consuming the auth server
- **`internal/`** — shared code

## 🔄 Flow

1. App registers → receives `client_id`/`client_secret`
2. `/init` checks session → redirects to select-user or login/register
3. After success → callback to app's redirect URL (success/failure)

## 🛠 Tech

`Go` · `Fiber` · `Postgres` · `Redis` · `Templ` · `Docker`

## 📦 Quick start

```bash
git clone https://github.com/m3rashid/central.git
cd central
docker compose up -d
```

> POC only (built in ~2 days). See [central-v2](https://github.com/m3rashid/central-v2) for the full implementation.

## 📄 License

MIT
