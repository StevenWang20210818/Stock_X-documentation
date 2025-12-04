# Stock Analysis Platform - Monorepo 架构文档

## 项目结构概览

```
stock-analysis-platform/
├── packages/              # 共享包（可被多个服务复用）
│   ├── shared-types/     # 共享类型定义
│   ├── shared-utils/     # 共享工具函数
│   └── shared-config/    # 共享配置（ESLint, Prettier, TSConfig）
├── services/             # 微服务
│   ├── auth-service/     # 认证服务
│   ├── user-service/     # 用户服务
│   ├── analysis-service/ # 分析服务
│   └── worker-service/   # 后台任务服务
├── frontend-app/         # 前端应用
├── infrastructure/       # 基础设施配置
│   ├── docker/          # Docker 配置
│   ├── k8s/             # Kubernetes 配置
│   └── terraform/       # Terraform 配置
└── scripts/             # 构建和部署脚本
```

## 依赖管理机制

### pnpm Workspace 工作原理

这个项目使用 **pnpm workspace** 进行依赖管理，核心特点：

#### 1. 多个 package.json 文件

每个服务和包都有自己的 `package.json`：

```
根目录/package.json          # 管理全局依赖和脚本
packages/shared-types/package.json
packages/shared-utils/package.json
services/auth-service/package.json
services/user-service/package.json
...
```

#### 2. 统一的 node_modules

- **根目录的 node_modules**：存放所有依赖（提升到顶层）
- **子包的 node_modules**：只包含符号链接（symlinks）

**优势**：
- 避免重复安装相同的依赖
- 节省磁盘空间
- 加快安装速度

#### 3. 内部包引用

服务可以直接引用 packages 中的共享包：

```json
// services/auth-service/package.json
{
  "dependencies": {
    "@stock-platform/shared-types": "workspace:*",
    "@stock-platform/shared-utils": "workspace:*"
  }
}
```

`workspace:*` 表示引用本地 workspace 中的包。

## 各部分功能详解

### 1. packages/ - 共享包

#### shared-types
**用途**：定义整个平台的 TypeScript 类型

```typescript
// 示例：用户类型
export interface User {
  id: string;
  email: string;
  role: 'admin' | 'user';
}

// 示例：股票数据类型
export interface StockData {
  symbol: string;
  price: number;
  timestamp: Date;
}
```

**被谁使用**：所有服务和前端应用

#### shared-utils
**用途**：提供通用工具函数

```typescript
// 示例：格式化函数
export function formatCurrency(amount: number): string {
  return `$${amount.toFixed(2)}`;
}

// 示例：验证函数
export function isValidEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

**被谁使用**：所有服务和前端应用

#### shared-config
**用途**：统一的代码规范配置

- `eslint-config.js` - ESLint 规则
- `prettier-config.js` - 代码格式化规则
- `tsconfig.base.json` - TypeScript 基础配置

**被谁使用**：所有 TypeScript 项目继承这些配置

### 2. services/ - 微服务

每个服务都是独立的应用，有自己的：
- `package.json` - 服务特定的依赖
- `src/` - 源代码
- `tsconfig.json` - 继承自 shared-config

#### auth-service
**职责**：
- 用户注册、登录
- JWT token 生成和验证
- 权限管理

#### user-service
**职责**：
- 用户信息管理
- 用户偏好设置
- 用户关注的股票列表

#### analysis-service
**职责**：
- 股票数据分析
- 技术指标计算
- 趋势预测

#### worker-service
**职责**：
- 定时任务（如每日数据更新）
- 消息队列处理
- 批量数据处理

### 3. frontend-app/ - 前端应用

**技术栈**：React/Vue/Next.js（待定）

**职责**：
- 用户界面
- 数据可视化
- 与后端服务交互

### 4. infrastructure/ - 基础设施

#### docker/
- `Dockerfile` - 各服务的容器化配置
- `docker-compose.yml` - 本地开发环境编排

#### k8s/
- Kubernetes 部署配置
- Service、Deployment、Ingress 定义

#### terraform/
- 云基础设施即代码
- 数据库、缓存、消息队列等资源定义

## 如何添加依赖

### 为特定服务添加依赖

```bash
# 在根目录执行
pnpm --filter auth-service add express

# 或者进入服务目录
cd services/auth-service
pnpm add express
```

### 为所有服务添加相同依赖

```bash
# 在根目录执行
pnpm -r add lodash
```

### 添加开发依赖

```bash
pnpm --filter auth-service add -D @types/express
```

### 添加到根目录（全局工具）

```bash
# 在根目录执行
pnpm add -D -w typescript
```

`-w` 表示添加到 workspace 根目录。

## 如何使用共享包

### 1. 在服务中引用共享类型

```typescript
// services/auth-service/src/index.ts
import { User } from '@stock-platform/shared-types';

function createUser(email: string): User {
  return {
    id: generateId(),
    email,
    role: 'user'
  };
}
```

### 2. 在服务中使用共享工具

```typescript
// services/user-service/src/profile.ts
import { formatCurrency, isValidEmail } from '@stock-platform/shared-utils';

function displayBalance(amount: number): string {
  return formatCurrency(amount);
}
```

### 3. 继承共享配置

```json
// services/auth-service/tsconfig.json
{
  "extends": "../../packages/shared-config/tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist"
  }
}
```

## 常用命令

### 安装所有依赖

```bash
pnpm install
```

### 构建所有包

```bash
pnpm -r build
```

### 运行特定服务

```bash
pnpm --filter auth-service dev
```

### 运行所有服务

```bash
pnpm -r dev
```

### 添加新的服务

```bash
# 1. 创建目录
mkdir services/new-service

# 2. 初始化 package.json
cd services/new-service
pnpm init

# 3. 添加共享依赖
pnpm add @stock-platform/shared-types@workspace:*
pnpm add @stock-platform/shared-utils@workspace:*
```

## 工作流程示例

### 场景：开发新功能

1. **修改共享类型**（如果需要）
   ```bash
   cd packages/shared-types
   # 编辑 src/index.ts
   pnpm build
   ```

2. **在服务中使用新类型**
   ```bash
   cd services/auth-service
   # 代码会自动使用最新的类型
   pnpm dev
   ```

3. **测试**
   ```bash
   pnpm test
   ```

### 场景：添加新的共享工具

1. **在 shared-utils 中添加函数**
   ```typescript
   // packages/shared-utils/src/validators.ts
   export function isValidStockSymbol(symbol: string): boolean {
     return /^[A-Z]{1,5}$/.test(symbol);
   }
   ```

2. **导出函数**
   ```typescript
   // packages/shared-utils/src/index.ts
   export * from './validators';
   ```

3. **在任何服务中使用**
   ```typescript
   import { isValidStockSymbol } from '@stock-platform/shared-utils';
   ```

## 最佳实践

### 1. 依赖管理
- ✅ 共享的依赖放在 packages 中
- ✅ 服务特定的依赖放在各自的 package.json
- ❌ 不要在多个服务中重复安装相同版本的依赖

### 2. 类型定义
- ✅ 所有共享类型放在 shared-types
- ✅ 服务内部类型放在服务的 types 目录
- ❌ 不要在多个地方重复定义相同的类型

### 3. 代码复用
- ✅ 通用逻辑提取到 shared-utils
- ✅ 业务逻辑保留在各自服务中
- ❌ 不要让服务之间直接相互依赖

### 4. 版本管理
- ✅ 使用 `workspace:*` 引用内部包
- ✅ 外部依赖使用固定版本或范围
- ❌ 不要混用不同版本的相同依赖

## 故障排查

### 依赖找不到

```bash
# 清理并重新安装
rm -rf node_modules
rm pnpm-lock.yaml
pnpm install
```

### 类型错误

```bash
# 重新构建共享包
pnpm --filter @stock-platform/shared-types build
pnpm --filter @stock-platform/shared-utils build
```

### 符号链接问题

```bash
# 重新链接 workspace
pnpm install --force
```

## 总结

这个 Monorepo 架构的核心优势：

1. **代码复用**：共享包避免重复代码
2. **类型安全**：统一的类型定义确保一致性
3. **依赖管理**：pnpm workspace 高效管理依赖
4. **独立部署**：每个服务可以独立构建和部署
5. **统一规范**：共享配置确保代码风格一致

每个服务都有自己的 `package.json`，但依赖会被提升到根目录的 `node_modules`，通过符号链接实现共享。
