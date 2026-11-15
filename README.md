# Central

Home-grown **OIDC/OAuth2** authorization server (Go). A POC for Google-style delegated login: register an app to get `client_id`/`client_secret`, run an authorization-code flow, consent screen, and callback. Built to learn OIDC/OAuth2, scopes, and permissions.

## Services

- `auth/` — authorization server (Fiber + Templ + Postgres + Redis): `/init`, `/login`, `/register`, `/select-user`, `/consent`, `/handle-consent`, `/discover`
- `campaigns/` — sample resource server ("contacts") that consumes the auth server
- `internal/` — shared code

## Flow

1. App registers → receives `client_id`/`client_secret`
2. `/init` checks session → redirects to select-user or login/register
3. After success → callback to app's redirect URL (success/failure)
4. Scopes/consent handled on the auth side

## Tech

Go · Fiber · Postgres · Redis · Templ · Docker

## Quick start

```bash
git clone https://github.com/m3rashid/central.git
cd central
docker compose up -d
# or manually: install go, postgres, redis, air, templ; fill auth/.env & campaigns/.env; run both services
```

> POC only (built in ~2 days). See [central-v2](https://github.com/m3rashid/central-v2) for the full implementation.

## License

MIT
