# Payload Cloudflare 模板

[![部署到 Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/payloadcms/payload/tree/main/templates/with-cloudflare-d1)

此模板配置了您开始任何项目所需的最基本设置。

## 快速开始

此模板可以通过点击按钮直接部署到 Cloudflare Workers，按钮会带您进入设置界面。

在那里，您可以将代码连接到 Github 或 Gitlab 等 git 提供商，命名您的 Workers、D1 数据库和 R2 存储桶，以及附加您需要的任何其他环境变量或服务。

## 快速开始 - 本地设置

要在本地启动此模板，请按照以下步骤操作：

### 克隆

点击上面的 `Deploy` 按钮后，您需要在本地机器上拥有此仓库的独立副本。Cloudflare 会将您的应用连接到 Github 等 git 提供商，您可以从那里访问您的代码。

### 本地开发

## 工作原理

开箱即用，使用 [`Wrangler`](https://developers.cloudflare.com/workers/wrangler/) 会自动为您创建本地绑定以连接到远程服务，它甚至可以创建您在 Cloudflare 中使用的服务的本地模拟。

我们已为您预配置了 Payload，包含以下内容：

### 集合

有关如何扩展此功能的详细信息，请参阅 [集合](https://payloadcms.com/docs/configuration/collections) 文档。

- #### Users（用户认证）

  用户是启用了认证的集合，可以访问管理面板。

  如需更多帮助，请参阅官方 [认证示例](https://github.com/payloadcms/payload/tree/main/examples/auth) 或 [身份验证](https://payloadcms.com/docs/authentication/overview#authentication-overview) 文档。

- #### Media（媒体）

  这是启用了上传功能的集合。

### 图片存储（R2）

图片将从 R2 存储桶提供服务，您可以进一步配置使用 CDN 直接为您的前端提供服务。

### D1 数据库

Worker 将直接访问 D1 SQLite 数据库，Wrangler 可以在本地连接到该数据库。请注意，您不会像其他提供商那样有连接字符串。

## 使用 Cloudflare

首先，在本地安装依赖项后，您需要通过运行以下命令来使用 Wrangler 进行身份验证：

```bash
pnpm wrangler login
```

这会带您到 Cloudflare 进行登录，然后您可以在本地使用 Wrangler CLI 进行任何操作。使用 `pnpm wrangler help` 查看所有可用选项。

Wrangler 非常智能，只需运行 `pnpm dev` 就会自动为本地开发绑定您的服务。

## 部署

当您准备部署时，首先确保您已创建了迁移：

```bash
pnpm payload migrate:create
```

然后运行以下命令：

```bash
pnpm run deploy
```

这将在 `production` 模式下启动 Wrangler，运行任何已创建的迁移，构建应用程序，然后将包部署到 Cloudflare。

就这样！如果您愿意，也可以将这些步骤移动到您的 CI 流水线中。

## 启用日志

默认情况下，您的 API 不启用日志。我们做出这个决定是因为它会占用您的配额，所以我们让它选择性加入。但您可以在 Cloudflare 面板中一键轻松启用日志，[查看文档](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#enable-workers-logs)。

## 已知问题

### GraphQL

我们目前正在等待 GraphQL 的一些问题在 [Workers 上游修复](https://github.com/cloudflare/workerd/issues/5175)，因此在部署时目前不保证完全支持 GraphQL。

### Worker 大小限制

由于 3mb 的包 [大小限制](https://developers.cloudflare.com/workers/platform/limits/#worker-size)，我们目前建议将此模板部署到付费 Workers 计划。我们正在积极努力减少我们的包占用空间，以更好地满足这一指标。

这也适用于您自己的代码，在导入大量库的情况下，您可能会发现自己受到包的限制。

## 问题

如果您有任何问题或疑问，请在 [Discord](https://discord.com/invite/payload) 上联系我们或开始一个 [GitHub 讨论](https://github.com/payloadcms/payload/discussions)。
