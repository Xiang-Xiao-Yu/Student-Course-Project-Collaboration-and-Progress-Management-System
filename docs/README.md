# 工程文档

[仓库首页](../README.md) · [需求规格说明书](需求规格说明书.md) · [工程与接口约定](P0-工程与契约约定.md) · [测试指引](../tests/README.md)

## 从源码运行

在 Windows 11 上准备 Git、Node.js `>=24.18.0` 和 pnpm `11.21.0`。在仓库根目录执行以下命令。

```powershell
pnpm install --frozen-lockfile
if (-not (Test-Path -LiteralPath .env)) { Copy-Item .env.example .env }
```

首次配置时，在本地 `.env` 中设置随机的 `JWT_SECRET`，并核对数据库路径。保留已有配置，勿提交密钥或本地数据。

```powershell
pnpm db:generate
pnpm db:migrate
pnpm dev
```

如需演示数据，可在迁移后对独立的开发数据库运行 `pnpm db:seed`。

## 代码目录

- `apps/desktop` 包含 Electron 客户端和 React 页面。
- `apps/api` 提供 NestJS 接口，`packages/shared` 定义前后端共享类型。
- `prisma` 保存 SQLite 数据模型和迁移，`scripts` 包含构建与打包脚本。
