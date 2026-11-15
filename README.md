# Central

Home-grown OIDC/OAuth2 server in Go. POC for delegated login, scopes, and permissions.

## Tech

Go · Postgres · Redis · Templ · Docker

## Flow

1. Register app → get `client_id` / `client_secret`
2. Init auth flow → login/register → callback with result
3. Manage users for any external app

> POC only. See [central-v2](https://github.com/m3rashid/central-v2) for the full implementation.

## Quick start

```bash
docker compose up -d
# or manually: install go, postgres, redis, air, templ; fill .env; run auth & campaigns
```

## License

MIT
