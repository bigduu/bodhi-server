# Bodhi Server · 菩提服务端

> 📖 For English, see **[README.md](./README.md)**

> Zenith 生态中的账号、计费、配额、密钥保险箱与 LLM 网关服务。

---

## 这是什么

如果你需要给多人提供统一的模型入口、集中保存 provider 凭据，并查看每个用户的用量与配额，bodhi-server 提供对应的 Go API 和浏览器管理界面。它是 Zenith 的**可选托管服务**；只想在自己的电脑上使用智能体，请从 [Bodhi](https://github.com/bigduu/Bodhi-AI) 或 [Bamboo](https://github.com/bigduu/Bamboo-agent) 开始。

服务需要 PostgreSQL、JWT 签名密钥和凭据加密密钥；Docker Compose 会构建管理界面与 Go 二进制，再启动服务。连接实际模型还需要 provider 凭据和相应配置，启动成功不等于模型请求已通过。

---

## 快速开始 / 开发

### Docker：从源码构建

`docker-compose.yml` 会拉起 PostgreSQL 16 与监听 `8080` 的 bodhi-server。Dockerfile 先用 Node.js 22 构建 React 管理面板，再用 Go 1.25 编译并嵌入该面板。两个加密相关变量是必填的：

```bash
git clone https://github.com/bigduu/bodhi-server.git
cd bodhi-server

# 32 字节 = 64 位十六进制，作为凭据加密密钥
export BODHI_ENCRYPTION_KEY=$(openssl rand -hex 32)
export BODHI_JWT_SECRET=$(openssl rand -hex 32)
export BODHI_DB_PASSWORD=$(openssl rand -hex 24)

docker compose up --build
```

启动后服务在 `http://localhost:8080`，健康检查 `GET /health`。数据库表由 `internal/database/schema.go` 在启动时自动迁移创建。

对同一数据库应保留并复用生成的密钥：更换加密密钥后将无法解密已有 provider 凭据。Compose 会将 8080 和 5432 端口映射到宿主机；这份快速开始适用于隔离开发环境。生产部署需要单独配置网络与 TLS。

### 本地裸跑

> 需要 Go 1.25、Node.js/npm 和一个可达的 PostgreSQL。

```bash
export BODHI_DB_URL="postgres://bodhi:bodhi@localhost:5432/bodhi?sslmode=disable"
export BODHI_ENCRYPTION_KEY=$(openssl rand -hex 32)
export BODHI_JWT_SECRET=$(openssl rand -hex 32)

(cd cmd/server/web && npm ci && npm run build)
go run ./cmd/server      # 启动服务
go build -o bodhi-server ./cmd/server   # 构建二进制
go test ./...            # 运行测试
```

Go 构建会嵌入生成的管理面板；浏览器路由回退到内嵌 `index.html`，`/health`、`/metrics`、`/api/*` 与 `/proxy/*` 仍由服务端路由处理。

## 源码入口

- [Docker Compose](docker-compose.yml) 和 [Dockerfile](Dockerfile)定义完整的本地构建与启动流程。
- [管理界面的 npm 脚本](cmd/server/web/package.json)和 [Vite 配置](cmd/server/web/vite.config.ts)定义前端构建。本地联调使用 [Go 内嵌服务](cmd/server/main.go)，界面与 API 共用一个源。
- [配置](internal/config/config.go)、[HTTP 路由](api/router/router.go)和 [provider 网关](internal/proxy/handler.go)定义服务变量、认证和转发行为。

## 许可证

项目自有代码和文档采用 [MIT 许可证](./LICENSE)。第三方组件保留各自的许可证和版权声明。
