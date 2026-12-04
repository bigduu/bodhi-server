# Bodhi Server

> 📖 中文版请看 **[README.zh-CN.md](./README.zh-CN.md)**

> An account, billing, quota, secret-vault, and LLM-gateway service for the Zenith ecosystem.

---

## What is this

Use bodhi-server when several users need a shared model gateway, centrally stored
provider credentials, and per-user usage and quota controls. It supplies a Go API
and browser administration interface. It is an **optional hosted service** in
Zenith; to use an agent on your own computer, start with
[Bodhi](https://github.com/bigduu/Bodhi-AI) or [Bamboo](https://github.com/bigduu/Bamboo-agent).

The service needs PostgreSQL, a JWT signing secret, and a credential-encryption key.
Docker Compose builds the admin interface and Go binary, then starts the service.
Real model calls also require provider credentials and configuration; a healthy
server alone does not establish that a provider request succeeds.

---

## Quick Start / Development

### Docker: build from source

`docker-compose.yml` brings up PostgreSQL 16 and bodhi-server on port `8080`. The Dockerfile builds the React admin panel with Node.js 22, then compiles and embeds it with the Go 1.25 toolchain. The two encryption-related variables are required:

```bash
git clone https://github.com/bigduu/bodhi-server.git
cd bodhi-server

# credential encryption key (32 bytes = 64 hex)
export BODHI_ENCRYPTION_KEY=$(openssl rand -hex 32)
export BODHI_JWT_SECRET=$(openssl rand -hex 32)
export BODHI_DB_PASSWORD=$(openssl rand -hex 24)

docker compose up --build
```

Service comes up at `http://localhost:8080`; health probe is `GET /health`. Tables are auto-migrated on boot by `internal/database/schema.go`.

Keep these generated secrets stable for the same database: changing the encryption
key prevents decryption of existing provider credentials. The Compose file exposes
ports 8080 and 5432 on the host; use an isolated development environment for this
quickstart. A production deployment needs its own network and TLS configuration.

### Run locally with Go

> Requires Go 1.25, Node.js/npm, and a reachable PostgreSQL.

```bash
export BODHI_DB_URL="postgres://bodhi:bodhi@localhost:5432/bodhi?sslmode=disable"
export BODHI_ENCRYPTION_KEY=$(openssl rand -hex 32)
export BODHI_JWT_SECRET=$(openssl rand -hex 32)

(cd cmd/server/web && npm ci && npm run build)
go run ./cmd/server      # start the server
go build -o bodhi-server ./cmd/server   # build the binary
go test ./...            # run tests
```

The Go build embeds the generated admin assets. Browser routes fall back to the embedded `index.html`; `/health`, `/metrics`, `/api/*`, and `/proxy/*` remain server routes.

## Source entry points

- [Docker Compose](docker-compose.yml) and the [Dockerfile](Dockerfile) define the local build and startup.
- The [admin UI npm scripts](cmd/server/web/package.json) and [Vite config](cmd/server/web/vite.config.ts) define the frontend build. Use the [embedded Go server](cmd/server/main.go) for same-origin UI and API development.
- See [configuration](internal/config/config.go), [HTTP routes](api/router/router.go), and the [provider gateway](internal/proxy/handler.go) for settings, authentication and request handling.

## License

Project-owned code and documentation are licensed under the [MIT License](./LICENSE).
Third-party components retain their respective licenses and copyright notices.
