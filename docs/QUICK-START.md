# 快速开始指南

## 回答你的核心问题

### Q1: 给不同的 service 添加 packages 是应用一个统一的 package.json 文件吗？

**答案：不是统一的，但是协同工作的。**

- **每个服务都有自己的 `package.json`**
- **根目录也有一个 `package.json`**
- **pnpm workspace 会协调它们**

示例：

```
根目录/package.json          ← 管理全局脚本和开发工具
services/auth-service/package.json  ← auth-service 的依赖
services/user-service/package.json  ← user-service 的依赖
```

### Q2: 是否都添加到同一个 node_modules 文件夹？

**答案：是的，主要在根目录的 node_modules。**

```
根目录/node_modules/          ← 所有依赖的实际位置
services/auth-service/node_modules/  ← 只有符号链接
services/user-service/node_modules/  ← 只有符号链接
```

**工作原理**：
1. 当你在 `auth-service` 中安装 `express`
2. pnpm 会把 `express` 安装到根目录的 `node_modules`
3. 在 `auth-service/node_modules` 创建一个符号链接指向根目录
4. 如果 `user-service` 也需要 `express`，会复用同一个安装

## 实际操作示例

### 场景 1：为 auth-service 添加 Express

```bash
# 方法 1：在根目录执行（推荐）
pnpm --filter auth-service add express

# 方法 2：进入服务目录
cd services/auth-service
pnpm add express
```

**结果**：
- `express` 被安装到 `根目录/node_modules/express`
- `services/auth-service/package.json` 添加了依赖声明
- `services/auth-service/node_modules` 创建符号链接

### 场景 2：多个服务需要相同的依赖

```bash
# auth-service 需要 lodash
pnpm --filter auth-service add lodash

# user-service 也需要 lodash
pnpm --filter user-service add lodash
```

**结果**：
- `lodash` 只在根目录安装一次
- 两个服务的 `package.json` 都声明了依赖
- 两个服务都通过符号链接访问同一个 `lodash`

### 场景 3：使用共享包

```bash
# 在 auth-service 中使用 shared-types
cd services/auth-service

# 添加依赖（注意 workspace:* 语法）
pnpm add @stock-platform/shared-types@workspace:*
```

**在代码中使用**：
```typescript
// services/auth-service/src/index.ts
import { User } from '@stock-platform/shared-types';
```

## 常见操作速查

### 安装依赖

```bash
# 安装所有依赖（首次克隆项目后）
pnpm install

# 为特定服务添加依赖
pnpm --filter <service-name> add <package-name>

# 为特定服务添加开发依赖
pnpm --filter <service-name> add -D <package-name>

# 为所有服务添加相同依赖
pnpm -r add <package-name>

# 添加到根目录（全局工具）
pnpm add -D -w <package-name>
```

### 运行服务

```bash
# 运行特定服务
pnpm --filter auth-service dev

# 运行所有服务
pnpm -r dev

# 构建特定服务
pnpm --filter auth-service build

# 构建所有服务
pnpm -r build
```

### 管理共享包

```bash
# 构建共享类型
pnpm --filter @stock-platform/shared-types build

# 构建所有共享包
pnpm --filter "./packages/**" build
```

## 依赖关系图

```
┌─────────────────────────────────────────┐
│         根目录 node_modules              │
│  (所有依赖的实际存储位置)                 │
│                                         │
│  ├── express/                           │
│  ├── lodash/                            │
│  ├── @stock-platform/shared-types/      │
│  └── ...                                │
└─────────────────────────────────────────┘
           ↑           ↑           ↑
           │           │           │
    (符号链接) (符号链接) (符号链接)
           │           │           │
    ┌──────┴───┐  ┌───┴────┐  ┌───┴────┐
    │ auth-    │  │ user-   │  │ analysis│
    │ service  │  │ service │  │ service │
    └──────────┘  └─────────┘  └─────────┘
```

## package.json 示例

### 根目录 package.json

```json
{
  "name": "stock-analysis-platform",
  "private": true,
  "scripts": {
    "dev": "pnpm -r dev",
    "build": "pnpm -r build",
    "test": "pnpm -r test"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "prettier": "^3.0.0"
  }
}
```

### 服务的 package.json

```json
{
  "name": "@stock-platform/auth-service",
  "version": "1.0.0",
  "scripts": {
    "dev": "ts-node src/index.ts",
    "build": "tsc"
  },
  "dependencies": {
    "express": "^4.18.0",
    "@stock-platform/shared-types": "workspace:*",
    "@stock-platform/shared-utils": "workspace:*"
  },
  "devDependencies": {
    "@types/express": "^4.17.0"
  }
}
```

### 共享包的 package.json

```json
{
  "name": "@stock-platform/shared-types",
  "version": "1.0.0",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc"
  },
  "devDependencies": {
    "typescript": "^5.0.0"
  }
}
```

## 关键概念总结

### 1. Workspace（工作空间）
- 由 `pnpm-workspace.yaml` 定义
- 包含多个子项目（packages 和 services）
- 统一管理依赖

### 2. Filter（过滤器）
- `--filter` 用于指定操作的目标
- 例如：`pnpm --filter auth-service add express`

### 3. Workspace Protocol（工作空间协议）
- `workspace:*` 表示引用本地包
- 确保使用最新的本地版本

### 4. 依赖提升（Hoisting）
- pnpm 自动将依赖提升到根目录
- 避免重复安装
- 节省空间和时间

## 下一步

1. **查看完整架构文档**：`docs/ARCHITECTURE.md`
2. **开始开发第一个服务**：参考 `services/auth-service`
3. **创建共享类型**：在 `packages/shared-types` 中定义
4. **配置开发环境**：设置 Docker 和数据库

## 需要帮助？

- 查看 `docs/ARCHITECTURE.md` 了解详细架构
- 查看各服务的 README（待创建）
- 参考 pnpm 官方文档：https://pnpm.io/workspaces
