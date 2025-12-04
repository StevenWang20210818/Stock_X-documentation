# Monorepo 实施指南 - 股票分析平台

## 📋 目录

1. [概述](#概述)
2. [为什么选择 Monorepo](#为什么选择-monorepo)
3. [项目结构](#项目结构)
4. [实施步骤](#实施步骤)
5. [配置文件](#配置文件)
6. [开发工作流](#开发工作流)
7. [CI/CD 配置](#cicd-配置)
8. [常见问题](#常见问题)

---

## 概述

本指南将帮助你设置一个 Monorepo（单一仓库）来管理股票分析平台的所有服务和前端应用。

**项目组成**：
- 4个后端微服务（Node.js + Python）
- 1个前端应用（React）
- 统一的文档系统（.kiro/specs）
- 共享的基础设施配置

**技术栈**：
- **包管理器**：pnpm（推荐）或 npm
- **Monorepo 工具**：pnpm workspaces
- **版本控制**：Git + GitHub
- **CI/CD**：GitHub Actions
- **容器化**：Docker + Docker Compose

---

## 为什么选择 Monorepo

### ✅ 优点

1. **文档统一管理**
   - 所有服务共享 `.kiro/specs` 文档
   - 修改一次，全部同步
   - 避免文档版本不一致

2. **开发体验好**
   - 一次克隆获得所有代码
   - 跨服务修改容易
   - 共享配置和工具

3. **依赖管理简单**
   - 共享依赖，减少重复安装
   - 统一版本管理
   - 减少磁盘空间占用

4. **CI/CD 简化**
   - 一个流水线管理所有服务
   - 智能检测变更，只构建修改的服务
   - 统一的测试和部署流程

5. **代码复用**
   - 共享类型定义
   - 共享工具函数
   - 共享配置文件

### ⚠️ 注意事项

- 仓库会比较大（但对你的项目规模来说不是问题）
- 需要配置 Monorepo 工具
- 团队成员需要了解 Monorepo 工作方式

---

## 项目结构

```
stock-analysis-platform/
├── .github/
│   └── workflows/              # GitHub Actions CI/CD
│       ├── ci.yml
│       ├── deploy-staging.yml
│       └── deploy-production.yml
├── .kiro/
│   └── specs/                  # 统一的文档系统
│       ├── en-US/
│       │   ├── stock-analysis-platform/
│       │   ├── services/
│       │   │   ├── auth-service/
│       │   │   ├── user-service/
│       │   │   ├── analysis-service/
│       │   │   └── worker-service/
│       │   └── frontend-app/
│       └── zh-CN/
│           └── (同样结构)
├── services/
│   ├── auth-service/           # 认证服务 (Node.js)
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── user-service/           # 用户服务 (Node.js)
│   │   └── (同样结构)
│   ├── analysis-service/       # 分析服务 (Python)
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   ├── pyproject.toml
│   │   └── requirements.txt
│   └── worker-service/         # 工作服务 (Python)
│       └── (同样结构)
├── frontend-app/               # 前端应用 (React)
│   ├── public/
│   ├── src/
│   ├── tests/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── vite.config.ts
├── packages/                   # 共享包
│   ├── shared-types/          # 共享 TypeScript 类型
│   │   ├── src/
│   │   │   ├── user.types.ts
│   │   │   ├── stock.types.ts
│   │   │   └── api.types.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── shared-utils/          # 共享工具函数
│   │   ├── src/
│   │   │   ├── validators.ts
│   │   │   ├── formatters.ts
│   │   │   └── logger.ts
│   │   └── package.json
│   └── shared-config/         # 共享配置
│       ├── eslint-config.js
│       ├── prettier-config.js
│       ├── tsconfig.base.json
│       └── package.json
├── infrastructure/             # 基础设施配置
│   ├── docker/
│   │   └── docker-compose.yml
│   ├── k8s/                   # Kubernetes 配置
│   │   ├── auth-service/
│   │   ├── user-service/
│   │   ├── analysis-service/
│   │   ├── worker-service/
│   │   └── frontend-app/
│   └── terraform/             # Terraform 配置（可选）
├── scripts/                    # 构建和部署脚本
│   ├── setup.sh
│   ├── build-all.sh
│   ├── test-all.sh
│   └── deploy.sh
├── .gitignore
├── .prettierrc
├── .eslintrc.js
├── pnpm-workspace.yaml        # pnpm workspace 配置
├── package.json               # 根级别 package.json
├── README.md
└── LICENSE
```


---

## 实施步骤

### 步骤 1：安装必要工具

```bash
# 1. 安装 Node.js 20 LTS
# 从 https://nodejs.org/ 下载安装

# 2. 安装 pnpm（推荐）
npm install -g pnpm

# 或者使用 Homebrew (macOS)
brew install pnpm

# 3. 验证安装
node --version    # 应该显示 v20.x.x
pnpm --version    # 应该显示 8.x.x 或更高

# 4. 安装 Python 3.11+（用于 Python 服务）
# 从 https://www.python.org/ 下载安装
python3 --version  # 应该显示 3.11.x 或更高

# 5. 安装 Docker Desktop
# 从 https://www.docker.com/products/docker-desktop 下载安装
docker --version
docker-compose --version
```

### 步骤 2：创建项目目录结构

```bash
# 创建项目根目录
mkdir stock-analysis-platform
cd stock-analysis-platform

# 初始化 Git
git init

# 创建主要目录
mkdir -p services/{auth-service,user-service,analysis-service,worker-service}
mkdir -p frontend-app
mkdir -p packages/{shared-types,shared-utils,shared-config}
mkdir -p infrastructure/{docker,k8s,terraform}
mkdir -p scripts
mkdir -p .github/workflows

# 复制现有的 .kiro 文档
# 如果你已经有 .kiro 目录，复制过来
# cp -r /path/to/existing/.kiro .
# 或者保持当前的 .kiro 目录
```

### 步骤 3：配置 pnpm Workspace

创建 `pnpm-workspace.yaml`：

```bash
cat > pnpm-workspace.yaml << 'EOF'
packages:
  # 所有服务
  - 'services/*'
  # 前端应用
  - 'frontend-app'
  # 共享包
  - 'packages/*'
EOF
```

### 步骤 4：创建根级别 package.json

```bash
cat > package.json << 'EOF'
{
  "name": "stock-analysis-platform",
  "version": "1.0.0",
  "private": true,
  "description": "Stock Analysis Platform - Monorepo",
  "scripts": {
    "dev:auth": "pnpm --filter auth-service dev",
    "dev:user": "pnpm --filter user-service dev",
    "dev:analysis": "pnpm --filter analysis-service dev",
    "dev:worker": "pnpm --filter worker-service dev",
    "dev:frontend": "pnpm --filter frontend-app dev",
    "dev:all": "pnpm --parallel --filter './services/*' --filter frontend-app dev",
    "build:all": "pnpm -r build",
    "test:all": "pnpm -r test",
    "lint:all": "pnpm -r lint",
    "clean": "pnpm -r clean && rm -rf node_modules",
    "docker:up": "docker-compose -f infrastructure/docker/docker-compose.yml up -d",
    "docker:down": "docker-compose -f infrastructure/docker/docker-compose.yml down",
    "docker:logs": "docker-compose -f infrastructure/docker/docker-compose.yml logs -f"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.3.0",
    "eslint": "^8.56.0",
    "prettier": "^3.1.0",
    "tsx": "^4.7.0"
  },
  "engines": {
    "node": ">=20.0.0",
    "pnpm": ">=8.0.0"
  }
}
EOF
```

### 步骤 5：创建 .gitignore

```bash
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
.pnpm-store/
__pycache__/
*.pyc
.Python
env/
venv/
.venv/

# Build outputs
dist/
build/
*.tsbuildinfo
.next/
out/

# Environment variables
.env
.env.local
.env.*.local
.env.development
.env.production

# IDE
.vscode/
.idea/
*.swp
*.swo
*.sublime-*

# OS
.DS_Store
Thumbs.db
*.log

# Testing
coverage/
.nyc_output/
.pytest_cache/

# Docker
docker-compose.override.yml

# Logs
logs/
*.log
npm-debug.log*
pnpm-debug.log*
yarn-debug.log*
yarn-error.log*
EOF
```

### 步骤 6：创建共享配置包

#### 6.1 创建 shared-config

```bash
cd packages/shared-config

# 创建 package.json
cat > package.json << 'EOF'
{
  "name": "@stock-platform/shared-config",
  "version": "1.0.0",
  "private": true,
  "description": "Shared configuration for Stock Analysis Platform",
  "main": "index.js",
  "files": [
    "*.js",
    "*.json"
  ]
}
EOF

# 创建 tsconfig.base.json
cat > tsconfig.base.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "moduleResolution": "node",
    "esModuleInterop": true,
    "strict": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "exclude": ["node_modules", "dist"]
}
EOF

# 创建 eslint-config.js
cat > eslint-config.js << 'EOF'
module.exports = {
  env: {
    node: true,
    es2022: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier',
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaVersion: 2022,
    sourceType: 'module',
  },
  plugins: ['@typescript-eslint'],
  rules: {
    '@typescript-eslint/no-explicit-any': 'warn',
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
  },
};
EOF

# 创建 prettier-config.js
cat > prettier-config.js << 'EOF'
module.exports = {
  semi: true,
  trailingComma: 'es5',
  singleQuote: true,
  printWidth: 100,
  tabWidth: 2,
  useTabs: false,
};
EOF

cd ../..
```

#### 6.2 创建 shared-types

```bash
cd packages/shared-types

cat > package.json << 'EOF'
{
  "name": "@stock-platform/shared-types",
  "version": "1.0.0",
  "private": true,
  "description": "Shared TypeScript types",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "clean": "rm -rf dist"
  },
  "devDependencies": {
    "typescript": "^5.3.0"
  }
}
EOF

mkdir -p src
cat > src/index.ts << 'EOF'
// User types
export interface User {
  id: string;
  email: string;
  role: 'user' | 'admin';
  createdAt: Date;
  updatedAt: Date;
}

export interface UserDTO {
  id: string;
  email: string;
  role: string;
  createdAt: string;
}

// Stock types
export interface Stock {
  symbol: string;
  name: string;
  exchange?: string;
  sector?: string;
  industry?: string;
}

// API response types
export interface ApiResponse<T> {
  data: T;
  message?: string;
}

export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, any>;
  traceId: string;
}
EOF

cat > tsconfig.json << 'EOF'
{
  "extends": "@stock-platform/shared-config/tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
EOF

cd ../..
```

#### 6.3 创建 shared-utils

```bash
cd packages/shared-utils

cat > package.json << 'EOF'
{
  "name": "@stock-platform/shared-utils",
  "version": "1.0.0",
  "private": true,
  "description": "Shared utility functions",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "clean": "rm -rf dist"
  },
  "devDependencies": {
    "typescript": "^5.3.0"
  }
}
EOF

mkdir -p src
cat > src/validators.ts << 'EOF'
export function isValidEmail(email: string): boolean {
  const emailRegex = /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i;
  return emailRegex.test(email);
}

export function isValidStockSymbol(symbol: string): boolean {
  const symbolRegex = /^[A-Z]{1,5}$/;
  return symbolRegex.test(symbol);
}

export function isStrongPassword(password: string): boolean {
  return (
    password.length >= 8 &&
    /[a-zA-Z]/.test(password) &&
    /[0-9]/.test(password)
  );
}
EOF

cat > src/formatters.ts << 'EOF'
export function formatDate(date: Date): string {
  return date.toISOString().split('T')[0];
}

export function formatCurrency(amount: number): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
  }).format(amount);
}

export function formatPercentage(value: number): string {
  return `${(value * 100).toFixed(2)}%`;
}
EOF

cat > src/index.ts << 'EOF'
export * from './validators';
export * from './formatters';
EOF

cat > tsconfig.json << 'EOF'
{
  "extends": "@stock-platform/shared-config/tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
EOF

cd ../..
```

### 步骤 7：初始化服务目录

为每个服务创建基本的 package.json：

```bash
# Auth Service
cd services/auth-service
cat > package.json << 'EOF'
{
  "name": "auth-service",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "vitest",
    "lint": "eslint src --ext .ts"
  },
  "dependencies": {
    "@stock-platform/shared-types": "workspace:*",
    "@stock-platform/shared-utils": "workspace:*",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.2",
    "bcrypt": "^5.1.1",
    "pg": "^8.11.3",
    "ioredis": "^5.3.2"
  },
  "devDependencies": {
    "@stock-platform/shared-config": "workspace:*",
    "@types/express": "^4.17.21",
    "@types/bcrypt": "^5.0.2",
    "@types/jsonwebtoken": "^9.0.5",
    "typescript": "^5.3.0",
    "tsx": "^4.7.0",
    "vitest": "^1.2.0"
  }
}
EOF
cd ../..

# 对其他服务重复类似的步骤...
```

### 步骤 8：安装依赖

```bash
# 在根目录安装所有依赖
pnpm install

# 这会安装所有服务和包的依赖
# pnpm 会自动处理 workspace 之间的链接
```

### 步骤 9：创建 README

```bash
cat > README.md << 'EOF'
# Stock Analysis Platform

股票分析平台 - 基于微服务架构的自动化股票新闻分析系统

## 项目结构

这是一个 Monorepo 项目，包含：

- **4个后端微服务**：认证、用户、分析、工作服务
- **1个前端应用**：React + Redux + Material-UI
- **共享包**：类型定义、工具函数、配置
- **统一文档**：`.kiro/specs` 目录

## 快速开始

### 前置要求

- Node.js 20+
- pnpm 8+
- Python 3.11+
- Docker Desktop

### 安装

```bash
# 克隆仓库
git clone https://github.com/yourusername/stock-analysis-platform.git
cd stock-analysis-platform

# 安装依赖
pnpm install
```

### 开发 - 20251202到此

```bash
# 启动所有服务（使用 Docker）
pnpm docker:up

# 开发单个服务
pnpm dev:auth      # 认证服务
pnpm dev:user      # 用户服务
pnpm dev:frontend  # 前端应用

# 开发所有服务（并行）
pnpm dev:all
```

### 测试

```bash
# 运行所有测试
pnpm test:all

# 运行特定服务的测试
pnpm --filter auth-service test
```

### 构建

```bash
# 构建所有服务
pnpm build:all

# 构建特定服务
pnpm --filter auth-service build
```

## 文档

详细文档位于 `.kiro/specs` 目录：

- **中文文档**：`.kiro/specs/zh-CN/`
- **英文文档**：`.kiro/specs/en-US/`

## 技术栈

### 后端
- Node.js 20 + TypeScript
- Express / Fastify
- Python 3.11 + FastAPI
- PostgreSQL 15
- Redis 7
- RabbitMQ
- ChromaDB

### 前端
- React 18 + TypeScript
- Redux Toolkit
- Material-UI
- Styled Components
- Vite

## 贡献

请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)

## 许可证

MIT
EOF
```


### 步骤 10：创建 GitHub 仓库并推送

```bash
# 添加所有文件
git add .

# 首次提交
git commit -m "chore: initial monorepo setup with specs and shared packages"

# 在 GitHub 上创建仓库
# 访问 https://github.com/new
# 创建名为 stock-analysis-platform 的仓库

# 关联远程仓库
git remote add origin https://github.com/yourusername/stock-analysis-platform.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

---

## 配置文件

### Docker Compose 配置

创建 `infrastructure/docker/docker-compose.yml`：

```yaml
version: '3.8'

services:
  # PostgreSQL 数据库
  postgres:
    image: postgres:15-alpine
    container_name: stock-platform-postgres
    environment:
      POSTGRES_DB: stockdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis 缓存
  redis:
    image: redis:7-alpine
    container_name: stock-platform-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # RabbitMQ 消息队列
  rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: stock-platform-rabbitmq
    environment:
      RABBITMQ_DEFAULT_USER: rabbitmq
      RABBITMQ_DEFAULT_PASS: rabbitmq
    ports:
      - "5672:5672"
      - "15672:15672"  # 管理界面
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ChromaDB 向量数据库
  chroma:
    image: chromadb/chroma:latest
    container_name: stock-platform-chroma
    ports:
      - "8000:8000"
    volumes:
      - chroma_data:/chroma/chroma
    environment:
      - IS_PERSISTENT=TRUE

volumes:
  postgres_data:
  redis_data:
  rabbitmq_data:
  chroma_data:
```

### ESLint 配置

创建根目录 `.eslintrc.js`：

```javascript
module.exports = {
  root: true,
  extends: ['@stock-platform/shared-config/eslint-config'],
  ignorePatterns: ['dist', 'node_modules', 'coverage'],
};
```

### Prettier 配置

创建根目录 `.prettierrc.js`：

```javascript
module.exports = require('@stock-platform/shared-config/prettier-config');
```

---

## 开发工作流

### 日常开发流程

#### 1. 启动开发环境

```bash
# 启动基础设施（数据库、缓存等）
pnpm docker:up

# 在新终端窗口启动认证服务
pnpm dev:auth

# 在新终端窗口启动前端
pnpm dev:frontend
```

#### 2. 创建新功能分支

```bash
# 从 develop 分支创建功能分支
git checkout develop
git pull origin develop
git checkout -b feature/user-authentication

# 进行开发...
```

#### 3. 提交代码

```bash
# 添加修改的文件
git add services/auth-service/
git add frontend-app/

# 提交（使用约定式提交）
git commit -m "feat(auth): implement user login and registration"

# 推送到远程
git push origin feature/user-authentication
```

#### 4. 创建 Pull Request

在 GitHub 上创建 PR，从 `feature/user-authentication` 到 `develop`

### 分支策略

```
main (生产环境)
  ↑
  merge
  ↑
develop (开发环境)
  ↑
  merge
  ↑
feature/* (功能分支)
```

**分支说明**：
- `main`：生产环境，只接受来自 `develop` 的合并
- `develop`：开发环境，日常开发的主分支
- `feature/*`：功能分支，从 `develop` 创建
- `hotfix/*`：紧急修复分支，从 `main` 创建

### 提交规范

使用约定式提交（Conventional Commits）：

```
<type>(<scope>): <subject>

<body>

<footer>
```

**类型（type）**：
- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档更新
- `style`: 代码格式（不影响代码运行）
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建过程或辅助工具的变动

**范围（scope）**：
- `auth`: 认证服务
- `user`: 用户服务
- `analysis`: 分析服务
- `worker`: 工作服务
- `frontend`: 前端应用
- `shared`: 共享包
- `infra`: 基础设施

**示例**：
```bash
feat(auth): implement JWT token refresh mechanism
fix(frontend): resolve login form validation issue
docs(readme): update installation instructions
chore(deps): upgrade typescript to 5.3.0
```

### 常用命令

```bash
# 安装新依赖到特定服务
pnpm --filter auth-service add express

# 安装开发依赖
pnpm --filter auth-service add -D @types/express

# 运行特定服务的脚本
pnpm --filter auth-service build
pnpm --filter auth-service test

# 运行所有服务的脚本
pnpm -r build    # 递归运行所有包的 build
pnpm -r test     # 递归运行所有包的 test

# 并行运行
pnpm --parallel -r dev

# 清理所有 node_modules
pnpm -r clean
rm -rf node_modules

# 重新安装
pnpm install
```

---

## CI/CD 配置

### GitHub Actions 工作流

创建 `.github/workflows/ci.yml`：

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  # 检测变更
  changes:
    runs-on: ubuntu-latest
    outputs:
      auth: ${{ steps.filter.outputs.auth }}
      user: ${{ steps.filter.outputs.user }}
      analysis: ${{ steps.filter.outputs.analysis }}
      worker: ${{ steps.filter.outputs.worker }}
      frontend: ${{ steps.filter.outputs.frontend }}
      shared: ${{ steps.filter.outputs.shared }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v2
        id: filter
        with:
          filters: |
            auth:
              - 'services/auth-service/**'
              - 'packages/**'
            user:
              - 'services/user-service/**'
              - 'packages/**'
            analysis:
              - 'services/analysis-service/**'
            worker:
              - 'services/worker-service/**'
            frontend:
              - 'frontend-app/**'
              - 'packages/shared-types/**'
            shared:
              - 'packages/**'

  # 构建共享包
  build-shared:
    needs: changes
    if: needs.changes.outputs.shared == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm --filter './packages/*' build

  # 测试认证服务
  test-auth:
    needs: [changes, build-shared]
    if: needs.changes.outputs.auth == 'true'
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm --filter auth-service test
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379

  # 测试前端
  test-frontend:
    needs: [changes, build-shared]
    if: needs.changes.outputs.frontend == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm --filter frontend-app test
      - run: pnpm --filter frontend-app build

  # Lint 检查
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm lint:all

  # 构建 Docker 镜像
  build-docker:
    needs: [test-auth, test-frontend]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Build and push auth-service
        uses: docker/build-push-action@v5
        with:
          context: ./services/auth-service
          push: true
          tags: yourusername/auth-service:latest
      - name: Build and push frontend
        uses: docker/build-push-action@v5
        with:
          context: ./frontend-app
          push: true
          tags: yourusername/frontend-app:latest
```

### 部署工作流

创建 `.github/workflows/deploy-production.yml`：

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Kubernetes
        uses: azure/k8s-deploy@v4
        with:
          manifests: |
            infrastructure/k8s/auth-service/
            infrastructure/k8s/user-service/
            infrastructure/k8s/frontend-app/
          images: |
            yourusername/auth-service:${{ github.sha }}
            yourusername/frontend-app:${{ github.sha }}
          kubectl-version: 'latest'
```

---

## 常见问题

### Q1: 如何添加新的服务？

```bash
# 1. 创建服务目录
mkdir services/new-service
cd services/new-service

# 2. 初始化 package.json
pnpm init

# 3. 添加到 workspace（已自动包含在 services/*）

# 4. 安装依赖
pnpm install

# 5. 在根目录添加开发脚本
# 编辑根 package.json，添加：
# "dev:new": "pnpm --filter new-service dev"
```

### Q2: 如何在服务间共享代码？

```bash
# 1. 在 packages/ 下创建新的共享包
mkdir packages/shared-new
cd packages/shared-new
pnpm init

# 2. 在需要使用的服务中添加依赖
cd services/auth-service
pnpm add @stock-platform/shared-new@workspace:*

# 3. 在代码中导入
import { something } from '@stock-platform/shared-new';
```

### Q3: 如何更新所有依赖？

```bash
# 检查过时的依赖
pnpm outdated -r

# 更新所有依赖到最新版本
pnpm update -r --latest

# 更新特定包
pnpm update typescript -r
```

### Q4: 如何处理 Python 服务？

Python 服务不使用 pnpm，但仍然在 Monorepo 中：

```bash
# 进入 Python 服务目录
cd services/analysis-service

# 创建虚拟环境
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
# 或 venv\Scripts\activate  # Windows

# 安装依赖
pip install -r requirements.txt

# 开发
python src/main.py
```

### Q5: 如何调试特定服务？

```bash
# 使用 VSCode 调试
# 创建 .vscode/launch.json：
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Auth Service",
      "runtimeExecutable": "pnpm",
      "runtimeArgs": ["--filter", "auth-service", "dev"],
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

### Q6: 如何清理和重置环境？

```bash
# 清理所有构建产物和依赖
pnpm clean
rm -rf node_modules
rm -rf services/*/node_modules
rm -rf frontend-app/node_modules
rm -rf packages/*/node_modules

# 重新安装
pnpm install

# 重新构建
pnpm build:all
```

---

## 下一步

1. ✅ 按照本指南设置 Monorepo
2. ✅ 推送到 GitHub
3. ✅ 配置 CI/CD
4. 🚀 开始开发认证服务
5. 🚀 开发前端登录功能
6. 🚀 前后端集成测试

## 参考资源

- [pnpm Workspaces 文档](https://pnpm.io/workspaces)
- [Monorepo 最佳实践](https://monorepo.tools/)
- [约定式提交规范](https://www.conventionalcommits.org/)
- [GitHub Actions 文档](https://docs.github.com/en/actions)

---

**文档版本**: 1.0.0  
**最后更新**: 2025-01-15  
**维护者**: Stock Analysis Platform Team
