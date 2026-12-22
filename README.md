# Bodhi Server

[Quickstart](#quickstart) · [Request routing](#request-routing) · [Development](#development) · [简体中文](README.zh-CN.md)

**Give your team one endpoint for multiple model providers.** Bodhi Server is a self-hosted Go gateway with a browser console. Manage accounts, store provider credentials, set individual quotas, and review usage and costs.

![An illustrated gateway request succeeds for Ava. Kai has reached the daily limit and gets HTTP 429 before the provider is called.](docs/demos/quota-en.svg)

*Example with a daily limit of 100 requests per user. Ava has made 62 calls. Kai has already made 100.*

This service is optional. For a personal AI assistant, install [Bodhi](https://github.com/bigduu/Bodhi-AI) on your desktop or use [Bamboo](https://github.com/bigduu/Bamboo-agent) in your terminal.

## Quickstart

Use Git, Docker Compose, and OpenSSL in an isolated development environment. [Compose](docker-compose.yml) publishes ports `8080` (web console and API) and `5432` (PostgreSQL 16) on the host. Configure networking and TLS separately for production.

### Start a fresh instance

```sh
git clone https://github.com/bigduu/bodhi-server.git
cd bodhi-server

export BODHI_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export BODHI_JWT_SECRET="$(openssl rand -hex 32)"
export BODHI_DB_PASSWORD="$(openssl rand -hex 24)"

docker compose up --build
```

Generate these values **once per new database**. Save them privately and restore them in future shells before restarting Compose. The encryption key is 32 bytes encoded as 64 hex characters. Replacing it prevents access to existing encrypted provider credentials.

The [Dockerfile](Dockerfile) builds the React console with Node.js 22 and embeds it into the Go 1.25 binary. The server applies [database migrations](internal/database/schema.go) at startup.

### Verify the service

Open [localhost:8080](http://localhost:8080) or run the health check from another terminal.

```sh
curl -fsS http://localhost:8080/health
```

Look for `"status":"ok"` and a version in the response. The [health check](api/handler/health_handler.go) verifies that the HTTP service responds. A model call also needs a gateway API key, a provider credential, and a configured model.

## Request routing

Choose the route that matches your client. The gateway authenticates the caller, checks the user's quota, and records usage for reporting.

| Goal | Route |
| --- | --- |
| Let the model registry choose a provider | Send a request with a `model` field to `/proxy/v1/chat/completions`. |
| Choose a provider explicitly | Use `/proxy/openai/`, `/proxy/anthropic/`, or `/proxy/gemini/` with the provider's API path. |
| Check your current usage | Sign in and request `GET /api/v1/billing/current`. |
| Review a user's limits as an administrator | Use `GET /api/v1/admin/users/{id}/quota`. |

In the illustration, the [quota check](internal/quota/checker.go) returns a daily limit error for Kai. The [gateway](internal/proxy/handler.go) returns HTTP `429` before forwarding the request. Check the response body to identify which limit applied.

## Development

For a local build, install Go 1.25, Node.js 22, npm, and PostgreSQL. Set `BODHI_DB_URL` to a reachable PostgreSQL connection URL and supply `BODHI_ENCRYPTION_KEY` and `BODHI_JWT_SECRET` as above. Stop the Compose app first if it occupies port 8080.

```sh
(cd cmd/server/web && npm ci && npm run build)
go test ./...
go build -o bodhi-server ./cmd/server
go run ./cmd/server
```

Build the [console](cmd/server/web/package.json) before compiling Go. The [embedded server](cmd/server/main.go) serves the UI and API from the same origin. Browser routes fall back to `index.html`. The server handles `/health`, admin-only `/metrics`, `/api/*`, and `/proxy/*` directly.

[Configuration](internal/config/config.go) · [HTTP routes](api/router/router.go) · [Vite settings](cmd/server/web/vite.config.ts) · [MIT license](LICENSE)
