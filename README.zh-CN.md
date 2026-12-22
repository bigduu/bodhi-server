# 菩提服务端 Bodhi Server

[快速开始](#快速开始) · [请求路由](#请求路由) · [本地开发](#本地开发) · [English](README.md)

**让团队通过一个入口使用多家模型服务。** 菩提服务端是一个可自行部署的 Go 网关。你可以在网页控制台管理账号、保存模型服务凭据、为每个用户设置配额，并查看用量和费用。

![网关处理示意图。Ava 收到模型回复，Kai 已达到每日上限，网关在调用模型前返回 HTTP 429。](docs/demos/quota-zh.svg)

*示例中，每人每天最多请求 100 次。Ava 已用 62 次，Kai 已用完 100 次。*

这是团队可选的服务。个人使用 AI 助手，可以安装[菩提桌面版](https://github.com/bigduu/Bodhi-AI/blob/main/README.zh-CN.md)，也可以在终端运行 [Bamboo](https://github.com/bigduu/Bamboo-agent/blob/dev/README.zh-CN.md)。

## 快速开始

请在隔离的开发环境中准备 Git、Docker Compose 和 OpenSSL。[Compose](docker-compose.yml) 会将网页控制台与 API 的 `8080` 端口、PostgreSQL 16 的 `5432` 端口映射到宿主机。生产环境需要另行配置网络与 TLS。

### 启动新实例

```sh
git clone https://github.com/bigduu/bodhi-server.git
cd bodhi-server

export BODHI_ENCRYPTION_KEY="$(openssl rand -hex 32)"
export BODHI_JWT_SECRET="$(openssl rand -hex 32)"
export BODHI_DB_PASSWORD="$(openssl rand -hex 24)"

docker compose up --build
```

**每个新数据库只生成一次**以上密钥和密码。请妥善保存，在新终端里重启 Compose 前恢复原值。凭据加密密钥为 32 字节，编码后是 64 个十六进制字符。更换密钥后将无法解密已保存的模型服务凭据。

[Dockerfile](Dockerfile) 用 Node.js 22 构建 React 控制台，再用 Go 1.25 将它嵌入服务程序。服务启动时会自动执行[数据库迁移](internal/database/schema.go)。

### 验证服务

打开 [localhost:8080](http://localhost:8080)，或在另一个终端执行健康检查。

```sh
curl -fsS http://localhost:8080/health
```

响应里应包含 `"status":"ok"` 和版本号。[健康检查](api/handler/health_handler.go)用于确认 HTTP 服务能响应。调用模型还需要网关 API 密钥、模型服务凭据和已配置的模型。

## 请求路由

根据客户端的需求选择接口。网关会验证调用者身份、检查用户配额，并记录用量供报表查询。

| 需求 | 接口 |
| --- | --- |
| 根据模型注册表自动选择服务商 | 向 `/proxy/v1/chat/completions` 发送带有 `model` 字段的请求。 |
| 指定模型服务商 | 在 `/proxy/openai/`、`/proxy/anthropic/` 或 `/proxy/gemini/` 后接服务商的 API 路径。 |
| 查看自己的当前用量 | 登录后请求 `GET /api/v1/billing/current`。 |
| 管理员查看指定用户的配额 | 使用 `GET /api/v1/admin/users/{id}/quota`。 |

上图中，Kai 触发了[每日请求次数限制](internal/quota/checker.go)，[网关](internal/proxy/handler.go)会在转发前返回 HTTP `429`。可以查看响应正文，确认触发的是哪一项限制。

## 本地开发

准备 Go 1.25、Node.js 22、npm 和 PostgreSQL。将 `BODHI_DB_URL` 设为可用的 PostgreSQL 连接地址，并按上文设置 `BODHI_ENCRYPTION_KEY` 和 `BODHI_JWT_SECRET`。如果 Compose 里的应用占用了 8080 端口，先停止该应用。

```sh
(cd cmd/server/web && npm ci && npm run build)
go test ./...
go build -o bodhi-server ./cmd/server
go run ./cmd/server
```

编译 Go 之前先构建[控制台](cmd/server/web/package.json)。[内嵌服务](cmd/server/main.go)让界面和 API 使用相同的源。浏览器页面路由回退到 `index.html`，服务端直接处理 `/health`、仅管理员可访问的 `/metrics`、`/api/*` 和 `/proxy/*`。

[配置](internal/config/config.go) · [HTTP 路由](api/router/router.go) · [Vite 设置](cmd/server/web/vite.config.ts) · [MIT 许可证](LICENSE)
