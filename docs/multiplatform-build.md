# Docker 多平台构建总结（amd64 + arm64）

## 1. 什么是多平台构建
- 多平台镜像指同一个镜像标签下，包含多个架构变体（如 `linux/amd64`、`linux/arm64`）。
- 拉取镜像时，容器运行时会按节点架构自动选择对应镜像层。
- 适用于混合架构集群（x86 + ARM）、本地 M 系列 Mac 开发、边缘节点部署等场景。

## 2. 核心工具链
- `docker buildx`：Docker 官方多平台构建工具。
- BuildKit：`buildx` 背后的构建引擎。
- 多平台构建通常需要 `docker-container` 驱动（不是默认 `docker` 驱动）。

## 3. Dockerfile 关键写法
- 构建阶段推荐使用：
  - `FROM --platform=$BUILDPLATFORM ...`
  - `ARG TARGETOS`
  - `ARG TARGETARCH`
- Go 项目交叉编译示例（适合当前项目）：

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.24-alpine AS builder
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src/mcp
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -o /out/zadig-mcp ./cmd/mcp-server.go
```

## 4. 标准构建流程
1. 登录镜像仓库（建议使用短期凭证，避免明文写入历史）：

```bash
docker login koderover.tencentcloudcr.com
```

2. 创建并启用 buildx builder（只需一次）：

```bash
docker buildx create --name multi-builder --driver docker-container --use
docker buildx inspect --bootstrap
```

3. 多平台构建并推送：

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f dockerfile \
  -t koderover.tencentcloudcr.com/test/zadig-mcp:1.0.0 \
  --push .
```

4. 查看 manifest 是否包含双架构：

```bash
docker buildx imagetools inspect koderover.tencentcloudcr.com/test/zadig-mcp:1.0.0
```

## 5. 你这次用到的命令要点
- 已使用过的关键命令是正确方向：
  - `docker buildx build --platform linux/amd64,linux/arm64 ... --push .`
- 推荐固定版本标签（如 `1.0.0`）并保留 `latest` 作为可选别名。

## 6. 常见报错与处理
- 报错：`Multi-platform build is not supported for the docker driver`
  - 原因：当前 builder 驱动是 `docker`，不支持多平台。
  - 处理：创建 `docker-container` 驱动的 builder（见上文第 4 节第 2 步）。

- 报错：push 鉴权失败
  - 检查：`docker login` 是否成功、账号是否有仓库推送权限。

- 报错：某架构构建失败
  - 检查 Dockerfile 是否写死了 `GOARCH=amd64`。
  - 改为使用 `TARGETOS/TARGETARCH`。

## 7. 安全建议（重要）
- 不要把 `docker login` 的明文 token 写入：
  - shell 历史
  - 文档
  - Git 仓库
- 建议使用：
  - 交互式登录
  - CI/CD 密钥管理（Secret / CI Variables）
  - 短期有效 token

## 8. 建议的发布规范
- 版本策略：
  - 正式发布：`vX.Y.Z`（如 `1.0.0`）
  - 日常测试：`latest` 或 `dev-<date>`
- 发布后执行一次 smoke test：
  - `amd64` 节点拉起验证
  - `arm64` 节点拉起验证
