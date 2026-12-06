<div align="center">

# Fastify 高性能反向代理服务器

[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D24.0.0-brightgreen.svg)](https://nodejs.org/)
[![Fastify](https://img.shields.io/badge/Fastify-5.x-blue.svg)](https://fastify.dev/)
[![reply-from](https://img.shields.io/badge/%40fastify%2Freply--from-12.x-informational.svg)](https://github.com/fastify/fastify-reply-from)
[![Release](https://img.shields.io/github/v/release/OuOumm/fastify-proxy)](https://github.com/OuOumm/fastify-proxy/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

一个基于 Fastify 5 + `@fastify/reply-from` 构建的高性能、轻量级反向代理服务器。
用一份 JSON 配置即可把任意前缀映射到上游站点，并支持「路径即 URL」的通用动态代理。
推送到 `main` 或打 `v*.*.*` 标签时，GitHub Actions 会自动构建多架构镜像并推送到 GHCR。

</div>

---

## 📑 目录

- [项目特性](#-项目特性)
- [工作原理](#-工作原理)
- [快速开始](#-快速开始)
- [配置参考](#-配置参考)
- [规则示例库](#-规则示例库)
- [HTTP 接口](#-http-接口)
- [部署](#-部署)
- [性能测试](#-性能测试)
- [安全加固](#-安全加固)
- [项目结构](#-项目结构)
- [开发指南](#-开发指南)
- [常见问题](#-常见问题)
- [更新日志](#-更新日志)
- [许可证](#-许可证)

## 🌟 项目特性

| 特性 | 说明 |
| --- | --- |
| ⚡ **极致性能** | 基于 Fastify 5，底层 `undici` 连接池复用，几乎零额外开销 |
| 🔐 **HTTPS 支持** | 单端口即可启动 TLS 服务，证书路径由配置指定 |
| 🔄 **双模式路由** | 静态前缀映射（`target` 拼接）与动态代理（路径即完整 URL） |
| 🧬 **请求头透传** | 完整转发 `cookie` / `authorization` / `accept-*` 等原始请求头，仅改写 `host` 与 `referer` |
| 🎛 **请求头覆盖** | 每条规则可注入或覆盖任意请求头（防盗链、鉴权、灰度标识等） |
| 📦 **单文件应用** | 核心逻辑仅 `app.js` 一个文件，约 30 行，无构建步骤 |
| 🐳 **开箱即用容器** | 多阶段精简镜像，支持 `linux/amd64` 与 `linux/arm64` |
| 📱 **内置错误页** | 带背景动画的响应式 404 / 503 页面，站点名可通过配置替换 |
| 🛡 **错误隔离** | 上游故障不会击穿进程，按请求粒度返回错误码 |

## 🧠 工作原理

整个代理的骨架只有这一段：

```js
config.rules.forEach(rule =>
  app.all(`${rule.prefix}*`, (req, reply) => {
    try {
      const path = req.url.slice(rule.prefix.length), url = rule.isDynamic ? new URL(path) : new URL(path, rule.target);
      reply.from(url.href, { rewriteRequestHeaders: () => ({ ...req.headers, host: url.host, referer: url.href, ...rule.headers }) });
    } catch { reply.code(503).type('text/html').send(html.replaceAll('{{name}}', '503 Origin Service Unavailable')); }
  })
);
```

### 请求生命周期

```
Client ──▶ Fastify 路由匹配 `${prefix}*`
        ├─ 去掉前缀，得到 path
        ├─ isDynamic ? new URL(path)           // path 必须是绝对 URL
        │            : new URL(path, target)   // 相对解析，拼到 target 上
        ├─ reply.from(url.href, { rewriteRequestHeaders })
        │     └─ 向上游发起请求（方法、Body、查询串原样带过去）
        └─◀ 上游状态码 / 响应头 / 响应体 原样回灌客户端
```

### 请求头处理

`rewriteRequestHeaders` 返回的是**完整替换**的请求头对象，所以必须显式展开原请求头，否则 `cookie`、`authorization` 等会全部丢失：

```js
{ ...req.headers,        // ① 客户端原始头（小写 key）
  host: url.host,        // ② 改写为上游域名（含端口），避免虚拟主机/CDN 认错站
  referer: url.href,     // ③ 改写为上游自身 URL，模拟站内请求
  ...rule.headers }      // ④ 规则配置最后覆盖，优先级最高
```

覆盖优先级：`req.headers` → `host` / `referer` → `rule.headers`。
因此 `"headers": { "referer": "https://imgur.com/" }` 能再次压掉默认的 `referer`。

### URL 拼接规则

`new URL(path, target)` 遵循标准 URL 相对解析：

| `target` | 请求路径 | 实际上游地址 |
| --- | --- | --- |
| `https://a.com/gh/` | `/gh/user/repo/f.js` | `https://a.com/gh/user/repo/f.js` |
| `https://a.com/gh/` | `/gh/user/repo/f.js?v=1` | `https://a.com/gh/user/repo/f.js?v=1` |
| `https://a.com/base` | `/x/f.js` | `https://a.com/f.js` ⚠️ `base` 被丢弃 |
| `https://a.com/base/` | `/x/f.js` | `https://a.com/base/x/f.js` |

> ⚠️ **`target` 想保留子路径就必须以 `/` 结尾**，否则以 `/` 开头的 path 会按绝对路径解析并丢掉 `target` 的路径部分。

### 已验证的运行时行为

| 场景 | 表现 |
| --- | --- |
| 静态规则 | 方法、查询串、Body、`cookie` / `authorization` 全部透传 ✅ |
| `rule.headers` 覆盖 | 优先级最高，可覆盖 `referer` / `host` ✅ |
| 上游 3xx | **不跟随**，状态码与绝对 `Location` 原样返回 ⚠️ |
| 上游连接错误 / 重置 | 返回 `500`（由 `reply-from` 错误通道处理） |
| 动态路径不是合法 URL | 同步抛 `TypeError` → `503 Origin Service Unavailable` |
| 响应头 | `set-cookie`、自定义头原样返回 ✅ |
| 监听地址 | `::`，同时接受 IPv4 / IPv6 |

## 🚀 快速开始

### 环境要求

- Node.js ≥ 24（使用内置 `fetch` / 现代 `undici`）
- pnpm ≥ 10.28.1（推荐，仓库带 `pnpm-lock.yaml`）

### 1. 克隆项目

```bash
git clone https://github.com/OuOumm/fastify-proxy.git
cd fastify-proxy
```

### 2. 安装依赖

```bash
pnpm install
# 或
npm install
```

### 3. 生成配置

```bash
cp config-demo.json config.json
```

`config.json` 已被 `.gitignore` 忽略，可以放心写入自己的规则。

### 4. 启动服务

| 命令 | 说明 |
| --- | --- |
| `pnpm start` | 生产模式，直接 `node app.js` |
| `pnpm dev` | 开发模式，`nodemon` 改动自动重启 |
| `pnpm watch` | Node 原生 `--watch` 监控模式 |
| `pnpm perf` | 性能压测（需先安装 `autocannon`，见[性能测试](#-性能测试)） |

默认监听 `http://localhost:23000`。访问根路径可见状态页：

```bash
curl -i http://localhost:23000/
```

## ⚙️ 配置参考

`config.json` 在启动时读取一次，**修改后需要重启进程**（`pnpm dev` / `pnpm watch` 会自动重启）。

### 顶层字段

```json
{
  "name": "404 Server",
  "port": 23000,
  "logger": true,
  "ssl": {
    "enabled": false,
    "key": "server.key",
    "cert": "server.crt"
  },
  "rules": []
}
```

| 字段 | 类型 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| `name` | string | ✅ | — | 站点名称，注入 404 / 503 页面标题 |
| `port` | number | ✅ | — | 监听端口（启用 SSL 时同样是该端口） |
| `logger` | boolean \| object | ❌ | `false` | Fastify `logger` 选项，`true` 为默认 pino 配置 |
| `ssl.enabled` | boolean | ❌ | `false` | `true` 时以 HTTPS 启动 |
| `ssl.key` | string | SSL 必填 | — | PEM 私钥路径，相对进程工作目录 |
| `ssl.cert` | string | SSL 必填 | — | PEM 证书路径 |
| `rules` | array | ✅ | — | 代理规则列表，按声明顺序注册 |

### 规则字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `prefix` | string | ✅ | 匹配前缀，建议以 `/` 结尾；实际注册为 `prefix*` |
| `target` | string | 静态必填 | 上游基地址，**想保留子路径需以 `/` 结尾** |
| `headers` | object | ❌ | 附加 / 覆盖请求头，优先级最高 |
| `isDynamic` | boolean | ❌ | `true` 时把前缀后的内容当作完整 URL 解析 |

### 配置校验

- 缺少 `config.json`、JSON 语法错误 → 进程启动即退出，提示 `config.json error, please check.`
- `ssl.enabled: true` 但证书文件不存在 → `readFileSync` 抛错，启动失败
- 规则未匹配到任何请求 → 落到全局 404

## 🧩 规则示例库

### 1. GitHub / jsDelivr 加速

```json
{
  "prefix": "/gh/",
  "target": "https://gcore.jsdelivr.net/gh/",
  "headers": { "x-proxy-by": "fastify-proxy" }
}
```

```text
https://raw.githubusercontent.com/user/repo/main/file.js
→ http://localhost:23000/gh/user/repo/main/file.js
→ https://gcore.jsdelivr.net/gh/user/repo/main/file.js
```

### 2. 图片代理 + 防盗链绕过

```json
{
  "prefix": "/imgur/",
  "target": "https://i.imgur.com/",
  "headers": { "referer": "https://imgur.com/" }
}
```

```text
http://localhost:23000/imgur/2.jpg → https://i.imgur.com/2.jpg
```

### 3. 动态通用代理

```json
{ "prefix": "/proxy/", "isDynamic": true }
```

```text
http://localhost:23000/proxy/https://example.com/api/data?q=1
→ https://example.com/api/data?q=1
```

> 前缀后的内容必须是**绝对 URL**（含协议），否则返回 503。

### 4. 单文件接口映射

```json
{
  "prefix": "/api/status",
  "target": "https://internal.example.com/health",
  "headers": { "x-internal-token": "change-me" }
}
```

### 5. 反向代理到内网服务

```json
{
  "prefix": "/console/",
  "target": "http://10.0.0.12:8080/",
  "headers": { "x-forwarded-proto": "https" }
}
```

> 内网 `http` 上游同样可用；本代理不做协议升级，前端 HTTPS 时请注意混合内容限制。

### 6. 多站点同端口分流

```json
{
  "rules": [
    { "prefix": "/a/", "target": "https://a.example.com/" },
    { "prefix": "/b/", "target": "https://b.example.com/" },
    { "prefix": "/cdn/", "target": "https://cdn.example.com/assets/", "headers": { "cache-control": "public, max-age=3600" } }
  ]
}
```

## 🔌 HTTP 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/` | 状态页，返回 `index.html` 并把 `{{name}}` 替换为 `config.name` |
| GET | `/favicon.ico` | 站点图标；文件缺失时返回 404 |
| ALL | `/{prefix}*` | 所有规则对应的代理入口，支持 GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS |
| ALL | `*` | 兜底 404 页面 |

- 所有代理入口都通过 `app.all` 注册，**任意 HTTP 方法**都会转发。
- 请求体直接流式转发，大文件上传不会全量驻留内存。
- 响应体同样流式回灌，适合大文件下载。

```bash
# 状态页
curl -i http://localhost:23000/

# 静态代理
curl -i http://localhost:23000/gh/user/repo/main/README.md

# 动态代理 POST
curl -X POST http://localhost:23000/proxy/https://httpbin.org/post \
  -H 'content-type: application/json' -d '{"hello":"world"}'
```

## 🚀 部署

### Docker 自动构建

工作流 `.github/workflows/docker-build.yml`：

- 触发：推送到 `main`、打 `v*.*.*` 标签、对 `main` 的 PR
- 平台：`linux/amd64`、`linux/arm64`
- 镜像：`ghcr.io/ououmm/fastify-proxy`
- 标签：分支名 / `pr-*` / `v1.2.3` / `v1.2`

### 使用 GHCR 镜像

```bash
docker pull ghcr.io/ououmm/fastify-proxy:latest
```

> GHCR 镜像默认私有，拉取前需 `docker login ghcr.io -u <user> -p <PAT>`（PAT 需 `read:packages`），或在包设置里改为 Public。

```bash
# 挂载自己的配置（推荐）
docker run -d --name fastify-proxy -p 23000:23000 \
  -v "$PWD/config.json:/app/config.json:ro" \
  ghcr.io/ououmm/fastify-proxy:latest
```

### 本地构建

```bash
docker build -t fastify-proxy .
docker run -d --name fastify-proxy -p 23000:23000 -v "$PWD/config.json:/app/config.json:ro" fastify-proxy
```

镜像内已内置一份由 `config-demo.json` 复制而来的 `/app/config.json`（SSL 关闭、仅示例规则），可直接启动；生产环境请挂载自己的配置覆盖。

### Docker Compose

```yaml
services:
  fastify-proxy:
    image: ghcr.io/ououmm/fastify-proxy:latest
    # build: .
    container_name: fastify-proxy
    ports:
      - "23000:23000"
    restart: unless-stopped
    environment:
      - NODE_ENV=production
    volumes:
      - ./config.json:/app/config.json:ro
      # 启用 HTTPS 时再挂载证书
      # - ./server.key:/app/server.key:ro
      # - ./server.crt:/app/server.crt:ro
```

```bash
docker compose up -d
docker compose logs -f
```

### 启用 HTTPS

1. 准备证书（自签示例）：

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout server.key -out server.crt -subj "/CN=localhost"
```

2. 配置中开启：

```json
{ "ssl": { "enabled": true, "key": "server.key", "cert": "server.crt" } }
```

3. 容器需要把证书挂进 `/app`（见上面的 compose 注释）。

`corepack prepare pnpm@latest --activate` 位于 Dockerfile 中，若需要锁定 pnpm 版本请修改为具体版本号以便缓存命中。

### 反向代理后面部署

本服务读取的是 `req.url`，不解析 `X-Forwarded-*`。若前置 Nginx/Caddy，请**保留原始路径前缀**直接转发：

```nginx
location / {
    proxy_pass http://127.0.0.1:23000;
    proxy_set_header Host $host;
    proxy_http_version 1.1;
    proxy_buffering off;          # 大文件/流式响应建议关闭缓冲
    proxy_read_timeout 300s;
    client_max_body_size 0;       # 不限上传大小
}
```

### systemd

```ini
[Unit]
Description=fastify-proxy
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/fastify-proxy
ExecStart=/usr/bin/node app.js
Restart=always
RestartSec=3
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

## 📊 性能测试

`test-performance.js` 使用 [autocannon](https://github.com/mcollina/autocannon) 覆盖静态规则与动态规则两条链路：

```bash
pnpm add -D autocannon
pnpm perf
```

脚本会自行 `spawn` 一个 `app.js` 进程，等待 2 秒后执行：

| 测试 | 并发 | 时长 | 目标 |
| --- | --- | --- | --- |
| 静态规则 | 100 | 10s | `/gh/...` → jsDelivr |
| 动态规则 | 100 | 10s | `/proxy/https://...` |

输出请求总数、平均延迟、吞吐（req/s）。压测结果主要受**上游网络**制约，本地回环上游才能反映代理自身开销。

> 建议压测时把 `logger` 设为 `false`，pino 在高并发下会成为瓶颈。

## 🛡 安全加固

本项目定位是「自用加固型反向代理」，默认策略偏开放，公网部署前请务必评估：

| 风险 | 说明 | 缓解 |
| --- | --- | --- |
| **开放代理 / SSRF** | `isDynamic: true` 允许访问任意 URL，包括 `http://127.0.0.1:*`、`http://169.254.169.254/`（云元数据）、内网段 | 仅在可信网络启用动态规则；加目标域名白名单；在网关层限制 IP |
| **无鉴权** | 任意人能使用你的代理出口 | 在规则 `headers` 或前置网关加 token 校验；用 `@fastify/basic-auth` 等插件加一层认证 |
| **Referer 被改写** | 所有请求都以「站内请求」身份发出，可能绕过部分防盗链 | 属预期行为，注意不要用它抓取有版权/授权限制的内容 |
| **请求头注入** | `rule.headers` 会覆盖客户端头 | 只在自己维护的配置里写这些值，不要把规则开放给用户提交 |
| **配置泄露** | `config.json` 可能含内网地址、token | 已加入 `.gitignore`，容器内用只读挂载 |
| **日志泄露** | `logger: true` 会记录完整 URL 与查询串 | 生产环境降低日志级别，避免记录敏感 query |
| **TLS 证书管理** | `server.key` 明文存放 | `.gitignore` 已忽略；容器内只读挂载；定期轮换 |

加固后的动态规则写法（配合网关白名单，或直接移除 `isDynamic` 规则）：

```json
{ "prefix": "/proxy/", "isDynamic": true, "headers": { "x-proxy-auth": "REPLACE_WITH_SECRET" } }
```

## 📁 项目结构

```text
fastify-proxy/
├── app.js                          # 全部服务逻辑（配置加载 / 路由 / 代理 / 错误页）
├── index.html                      # 状态页模板，占位符 {{name}}
├── favicon.ico                     # 站点图标（可选，缺失返回 404）
├── config-demo.json                # 配置示例，可直接复制为 config.json
├── config.json                     # 本地运行时配置（.gitignore 忽略）
├── server.key / server.crt         # 本地 TLS 证书（.gitignore 忽略）
├── test-performance.js             # autocannon 压测脚本
├── package.json                    # 依赖与脚本
├── pnpm-lock.yaml                  # 依赖锁定
├── Dockerfile                      # node:24-alpine 运行镜像
├── .dockerignore
├── .github/workflows/docker-build.yml  # 多架构镜像构建与推送
├── LICENSE
└── README.md
```

## 🧪 开发指南

### 本地调试

```bash
# 终端 1：启动代理
pnpm dev

# 终端 2：起一个回显上游，验证头透传
node -e "require('http').createServer((q,s)=>s.end(JSON.stringify(q.headers))).listen(3000)"

# 终端 3：把 /echo/ 指向上游后在 config.json 中加入规则
curl -H 'Cookie: a=1' http://localhost:23000/echo/x
```

### 提交规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

| 前缀 | 用途 |
| --- | --- |
| `feat` | 新功能 |
| `fix` | 缺陷修复 |
| `docs` | 文档变更 |
| `refactor` | 重构（不改行为） |
| `perf` | 性能优化 |
| `chore` | 构建 / 依赖 / 工具 |

示例：`fix(proxy): 透传客户端原始请求头`

### 发布流程

```bash
# 1. 同步 main
git checkout main && git pull

# 2. 打标签并推送（触发镜像构建）
git tag -a v1.0.0 -m "v1.0.0"
git push origin v1.0.0

# 3. 创建 Release
gh release create v1.0.0 --generate-notes --title "v1.0.0"
```

标签推送后 Actions 会产出 `ghcr.io/ououmm/fastify-proxy:1.0.0` 与 `:1.0`。

### 代码风格

- ES Module（`"type": "module"`），无构建步骤
- 无分号、单引号、2 空格缩进（与现有文件保持一致）
- 依赖升级：`pnpm up --latest` 后跑一遍 `pnpm perf` 确认无回归

## 🙋‍♂️ 常见问题

**Q：代理返回 503 Origin Service Unavailable？**
静态规则检查 `target` 是否为合法 URL；动态规则则要求前缀后是**完整绝对 URL**（`https://...`）。相对路径会抛 `TypeError`。

**Q：明明配了 `/gh/` → `https://cdn/gh/`，请求 `/gh/a/b.js` 却打到了 `https://cdn/a/b.js`？**
`target` 少了结尾斜杠。改成 `https://cdn/gh/` 才能保留子路径，见 [URL 拼接规则](#url-拼接规则)。

**Q：上游返回 302，客户端却跳转到了上游域名？**
`reply-from` 不跟随重定向，`Location` 原样透传。需要让客户端跳回代理时，在规则上改写 `location` 响应头（需在 `reply.from` 后用 `reply.header` / 钩子处理）。

**Q：上游偶尔 500，日志里是 `Connection Reset` / `ECONNRESET`？**
上游主动断开或网络抖动，`reply-from` 归类为 500。可在外层加 `onError` 定制错误页，或对上游做健康检查。

**Q：Cookie / Authorization 没传到上游？**
确认使用的是当前版本——早期版本 `rewriteRequestHeaders` 未展开 `req.headers`，会丢头；`v1.0.0` 起已修复。

**Q：改完 `config.json` 没生效？**
配置只在启动时读取一次，需重启（`pnpm dev` / `pnpm watch` 会自动重启）。

**Q：容器启动就退出？**
若挂载的 `config.json` 里 `ssl.enabled: true`，证书文件必须同时挂进容器对应路径；否则 `readFileSync` 抛错退出。

**Q：能部署到 Serverless / 云平台吗？**
只要能运行 Node.js 24 并允许挂载 `config.json`（及可选证书）即可；注意平台是否限制出站请求与长连接。

## 📝 更新日志

### v1.0.0

- **修复**：`rewriteRequestHeaders` 补齐 `...req.headers`，恢复 `cookie`、`authorization`、`accept-*` 等原始请求头透传（此前仅转发 `host` / `referer` 与规则头）
- **修复**：`Dockerfile` 生成的内置配置关闭 SSL，避免证书缺失导致容器启动即崩溃；`EXPOSE` 收敛为实际监听端口
- **文档**：重写 README，补充工作原理、URL 拼接规则、运行时行为验证结论、安全加固建议、部署与发布流程
- **配置**：`config-demo.json` 默认关闭 SSL，启用方式与证书挂载说明见 README
- **脚本**：新增 `pnpm perf` 压测入口

完整历史见 [Commits](https://github.com/OuOumm/fastify-proxy/commits/main)。

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源协议。

---

<div align="center">
  <p>如果这个项目对你有帮助，请给个 ⭐️ 支持一下！</p>
  <p><sub>Built with ❤️ by <a href="https://github.com/OuOumm">@OuOumm</a></sub></p>
</div>
