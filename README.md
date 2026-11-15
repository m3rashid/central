<div align="center">

# 🔐 Central

### Home-grown OIDC/OAuth2 authorization server in Go

[![Go](https://img.shields.io/badge/Go-1.21-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev)
[![Postgres](https://img.shields.io/badge/Postgres-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

![demo](https://github.com/m3rashid/central/assets/64685317/7ae7ce50-45a7-485f-8b01-61a0f83d35dd)

</div>

---

## 📖 Overview

**Central** is a from-scratch OIDC/OAuth2 authorization server built to learn delegated login, scopes, and permissions. Register an app to receive `client_id`/`client_secret`, then run a Google-style authorization-code flow with a consent screen and callback. A sample resource server ("contacts"/campaigns) consumes it.

> Built as a POC in ~2 days. See [central-v2](https://github.com/m3rashid/central-v2) for the full implementation.

## ✨ Features

- 🔑 **App registration** → `client_id` / `client_secret`
- 🔄 **Authorization-code flow** with session handling
- 👤 **Login / register / select-user** screens
- ✅ **Consent screen** with scope display
- 🔍 **Discovery endpoint** for resource servers
- 🏢 **Multi-service** — auth server + resource server (campaigns)
- 🐳 **Dockerized** with Postgres + Redis

## 🏗 Architecture

```
central/
├── auth/           # authorization server (Fiber + Templ + Postgres + Redis)
│   ├── handlers/   # flow, login, register, consent, discovery
│   ├── models/     # users, clients, sessions
│   └── utils/      # db, helpers
├── campaigns/      # sample resource server ("contacts")
├── internal/       # shared helpers, models, discovery
├── docker-compose.yml
└── pg-init-scripts/
```

### Auth endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/init` | Start auth flow |
| GET/POST | `/login` | Login screen / handler |
| GET/POST | `/register` | Register screen / handler |
| GET | `/select-user` | Select active user |
| GET | `/consent` | Consent screen |
| GET | `/handle-consent` | Process consent |
| GET | `/discover` | Discover resource servers |

## 🛠 Tech stack

`Go` · `Fiber` · `Postgres` · `Redis` · `Templ` · `Docker`

## 📦 Quick start

```bash
git clone https://github.com/m3rashid/central.git
cd central
docker compose up -d
```

Or manually: install Go, Postgres, Redis, air, templ; fill `auth/.env` and `campaigns/.env`; run both services.

## 🗺 Roadmap

- [ ] Scope enforcement on frontend
- [ ] Refresh tokens
- [ ] PKCE support
- [ ] Admin dashboard

## 📄 License

MIT © [m3rashid](https://github.com/m3rashid)
