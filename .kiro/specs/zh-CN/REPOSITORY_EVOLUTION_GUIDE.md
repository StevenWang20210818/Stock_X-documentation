# 仓库架构演进指南

## 📋 目录

1. [概述](#概述)
2. [演进路径](#演进路径)
3. [阶段1：纯 Monorepo（1-5人团队）](#阶段1纯-monorepo1-5人团队)
4. [阶段2：Monorepo + 权限管理（5-15人团队）](#阶段2monorepo--权限管理5-15人团队)
5. [阶段3：混合架构（15-30人团队）](#阶段3混合架构15-30人团队)
6. [阶段4：完全 Multi-repo（30+人团队）](#阶段4完全-multi-repo30人团队)
7. [迁移工具和脚本](#迁移工具和脚本)
8. [决策矩阵](#决策矩阵)
9. [最佳实践](#最佳实践)

---

## 概述

本指南描述了股票分析平台仓库架构的演进策略，从小团队的 Monorepo 到大团队的 Multi-repo 的渐进式演进路径。

### 核心原则

1. **渐进式演进**：根据团队规模和需求逐步调整
2. **保留灵活性**：每个阶段都可以回退或停留
3. **最小化风险**：避免一次性大规模重构
4. **保持独立性**：即使在 Monorepo 中也保持服务独立性

### 演进触发因素

- 团队规模扩大
- 服务复杂度增加
- 需要更细粒度的权限控制
- 不同服务的发布周期差异
- 跨团队协作模式变化

---

## 演进路径

```
阶段1: 纯 Monorepo
    ↓ (团队 > 5人)
阶段2: Monorepo + 权限管理
    ↓ (团队 > 15人)
阶段3: 混合架构 (Monorepo + 镜像仓库)
    ↓ (团队 > 30人 或 服务完全独立)
阶段4: 完全 Multi-repo
```

每个阶段都是可选的，可以根据实际情况停留在任何阶段。

---

## 阶段1：纯 Monorepo（1-5人团队）

### 适用场景

- ✅ 团队规模：1-5人
- ✅ 项目初期，快速迭代
- ✅ 服务间频繁协作
- ✅ 需要统一文档管理
- ✅ 共享代码较多

### 架构特点

```
stock-analysis-platform/ (单一仓库)
├── .kiro/specs/              # 统一文档
├── services/
│   ├── auth-service/
│   ├── user-service/
│   ├── analysis-service/
│   └── worker-service/
├── frontend-app/
├── packages/                 # 共享包
└── infrastructure/
```

### 优势

- 🚀 开发速度快
- 📚 文档统一管理
- 🔄 跨服务修改容易
- 🧪 集成测试简单
- 📦 依赖管理简单

### 工作流

```bash
# 克隆仓库
git clone https://github.com/yourorg/stock-analysis-platform.git

# 安装依赖
pnpm install

# 开发任意服务
pnpm dev:auth
pnpm dev:frontend

# 一次提交修改多个服务
git add services/auth-service frontend-app
git commit -m "feat: implement user authentication"
```

### 何时进入下一阶段

- ⚠️ 团队成员 > 5人
- ⚠️ 开始有专门的团队负责不同服务
- ⚠️ 需要更细粒度的代码审查
- ⚠️ CI/CD 时间过长

### 实施指南

参考：`.kiro/specs/zh-CN/MONOREPO_SETUP_GUIDE.md`


---

## 阶段2：Monorepo + 权限管理（5-15人团队）

### 适用场景

- ✅ 团队规模：5-15人
- ✅ 有专门的团队负责不同服务
- ✅ 需要代码审查和权限控制
- ✅ 仍需要跨服务协作
- ✅ 使用 GitHub Enterprise 或类似平台

### 架构特点

保持 Monorepo 结构，但增加权限管理：

```
stock-analysis-platform/ (单一仓库 + 权限控制)
├── .github/
│   ├── CODEOWNERS           # 代码所有者配置
│   └── workflows/           # 路径过滤的 CI/CD
├── .kiro/specs/
├── services/
│   ├── auth-service/        # @org/auth-team
│   ├── user-service/        # @org/user-team
│   ├── analysis-service/    # @org/data-team
│   └── worker-service/      # @org/data-team
├── frontend-app/            # @org/frontend-team
└── packages/                # @org/platform-leads
```

### 配置 CODEOWNERS

创建 `.github/CODEOWNERS`：

```bash
# 全局所有者
* @org/platform-leads

# 认证服务
/services/auth-service/ @org/auth-team
/services/auth-service/src/security/ @org/security-team

# 用户服务
/services/user-service/ @org/user-team

# 分析服务
/services/analysis-service/ @org/data-team

# 工作服务
/services/worker-service/ @org/data-team

# 前端应用
/frontend-app/ @org/frontend-team

# 共享包（需要多团队审查）
/packages/ @org/platform-leads

# 基础设施
/infrastructure/ @org/devops-team

# 文档
/.kiro/specs/ @org/tech-writers @org/platform-leads
```

### 配置分支保护规则

在 GitHub 中设置：

```yaml
Branch: main
Protection Rules:
  - Require pull request reviews: 2
  - Require review from Code Owners: Yes
  - Require status checks to pass: Yes
  - Require branches to be up to date: Yes
  - Include administrators: No

Path-specific rules:
  - services/auth-service/**
    Required reviewers: @org/auth-team, @org/security-team
    Required checks: auth-service-tests
  
  - frontend-app/**
    Required reviewers: @org/frontend-team
    Required checks: frontend-tests
```

### 智能 CI/CD 配置

创建 `.github/workflows/ci.yml`：

```yaml
name: CI

on:
  pull_request:
    branches: [main, develop]

jobs:
  # 检测变更
  changes:
    runs-on: ubuntu-latest
    outputs:
      auth: ${{ steps.filter.outputs.auth }}
      user: ${{ steps.filter.outputs.user }}
      frontend: ${{ steps.filter.outputs.frontend }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v2
        id: filter
        with:
          filters: |
            auth:
              - 'services/auth-service/**'
            user:
              - 'services/user-service/**'
            frontend:
              - 'frontend-app/**'

  # 只测试有变更的服务
  test-auth:
    needs: changes
    if: needs.changes.outputs.auth == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm --filter auth-service test

  test-frontend:
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm --filter frontend-app test
```

### 团队组织结构

```
Organization: stock-analysis-platform
├── Teams:
│   ├── platform-leads (Admin)
│   │   └── 全局管理员
│   ├── auth-team (Write)
│   │   └── 负责认证服务
│   ├── user-team (Write)
│   │   └── 负责用户服务
│   ├── data-team (Write)
│   │   └── 负责分析和工作服务
│   ├── frontend-team (Write)
│   │   └── 负责前端应用
│   ├── security-team (Read + Required Reviewer)
│   │   └── 安全审查
│   └── devops-team (Write)
│       └── 基础设施和 CI/CD
```

### 工作流示例

```bash
# 前端开发者修改前端代码
git checkout -b feature/login-ui
# 修改 frontend-app/
git commit -m "feat(frontend): add login UI"
git push origin feature/login-ui

# GitHub 自动触发：
# 1. CODEOWNERS 检查 → 需要 @org/frontend-team 审查
# 2. CI/CD → 只运行 frontend-tests
# 3. 分支保护 → 需要 1 个审查者批准

# 前端开发者修改认证服务 API
git checkout -b fix/auth-endpoint
# 修改 services/auth-service/
git commit -m "fix(auth): update login endpoint"
git push origin fix/auth-endpoint

# GitHub 自动触发：
# 1. CODEOWNERS 检查 → 需要 @org/auth-team 和 @org/security-team 审查
# 2. CI/CD → 运行 auth-service-tests
# 3. 分支保护 → 需要 2 个审查者批准
```

### 优势

- ✅ 保留 Monorepo 的所有优势
- ✅ 细粒度的权限控制
- ✅ 智能的 CI/CD（只测试变更的服务）
- ✅ 强制代码审查流程
- ✅ 团队独立性增强

### 何时进入下一阶段

- ⚠️ 团队成员 > 15人
- ⚠️ 不同团队的工作节奏差异大
- ⚠️ CI/CD 仍然太慢
- ⚠️ 团队希望有完全独立的仓库
- ⚠️ 需要不同的发布周期


---

## 阶段3：混合架构（15-30人团队）

### 适用场景

- ✅ 团队规模：15-30人
- ✅ 多个独立团队
- ✅ 需要团队独立性
- ✅ 但仍需要全局视图和集成测试
- ✅ 需要灵活的发布周期

### 架构特点

**保留 Monorepo 作为主仓库 + 创建镜像仓库供团队开发**

```
主仓库（Platform 团队维护）:
stock-analysis-platform (Monorepo)
    ↓ 自动同步
    ├─→ stock-analysis-auth-service (Auth 团队)
    ├─→ stock-analysis-user-service (User 团队)
    ├─→ stock-analysis-analysis-service (Data 团队)
    ├─→ stock-analysis-worker-service (Data 团队)
    └─→ stock-analysis-frontend (Frontend 团队)
```

### 同步策略

#### 方式1：Git Subtree（推荐）

```bash
# 在 Monorepo 中设置远程仓库
git remote add auth-remote https://github.com/yourorg/stock-analysis-auth-service.git
git remote add frontend-remote https://github.com/yourorg/stock-analysis-frontend.git

# 推送到独立仓库
git subtree push --prefix=services/auth-service auth-remote main
git subtree push --prefix=frontend-app frontend-remote main

# 从独立仓库拉取更新
git subtree pull --prefix=services/auth-service auth-remote main
git subtree pull --prefix=frontend-app frontend-remote main
```

#### 方式2：自动化同步脚本

创建 `scripts/sync-to-repos.sh`：

```bash
#!/bin/bash

# 从 Monorepo 同步到独立仓库

SERVICES=(
  "services/auth-service:stock-analysis-auth-service"
  "services/user-service:stock-analysis-user-service"
  "services/analysis-service:stock-analysis-analysis-service"
  "services/worker-service:stock-analysis-worker-service"
  "frontend-app:stock-analysis-frontend"
)

for service in "${SERVICES[@]}"; do
  IFS=':' read -r path repo <<< "$service"
  
  echo "Syncing $path to $repo..."
  
  # 使用 git subtree split
  git subtree split --prefix=$path -b temp-$repo
  
  # 推送到独立仓库
  git push https://github.com/yourorg/$repo.git temp-$repo:main --force
  
  # 清理临时分支
  git branch -D temp-$repo
  
  echo "✓ $repo synced"
done

echo "All services synced successfully!"
```

创建 `scripts/sync-from-repos.sh`：

```bash
#!/bin/bash

# 从独立仓库同步回 Monorepo

SERVICES=(
  "services/auth-service:stock-analysis-auth-service"
  "services/user-service:stock-analysis-user-service"
  "services/analysis-service:stock-analysis-analysis-service"
  "services/worker-service:stock-analysis-worker-service"
  "frontend-app:stock-analysis-frontend"
)

for service in "${SERVICES[@]}"; do
  IFS=':' read -r path repo <<< "$service"
  
  echo "Pulling updates from $repo to $path..."
  
  # 从独立仓库拉取
  git subtree pull --prefix=$path \
    https://github.com/yourorg/$repo.git main \
    --squash -m "chore: sync $repo to monorepo"
  
  echo "✓ $path updated"
done

echo "All services synced from independent repos!"
```

#### 方式3：GitHub Actions 自动同步

创建 `.github/workflows/sync-to-repos.yml`：

```yaml
name: Sync to Independent Repos

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  sync-auth:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Sync auth-service
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          
          git subtree split --prefix=services/auth-service -b auth-split
          git push https://x-access-token:${{ secrets.SYNC_TOKEN }}@github.com/yourorg/stock-analysis-auth-service.git auth-split:main --force
          git branch -D auth-split

  sync-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Sync frontend
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          
          git subtree split --prefix=frontend-app -b frontend-split
          git push https://x-access-token:${{ secrets.SYNC_TOKEN }}@github.com/yourorg/stock-analysis-frontend.git frontend-split:main --force
          git branch -D frontend-split
```

### 工作流

#### Auth 团队的日常工作

```bash
# 1. 在独立仓库工作
git clone https://github.com/yourorg/stock-analysis-auth-service.git
cd stock-analysis-auth-service

# 2. 开发新功能
git checkout -b feature/oauth
# ... 开发 ...
git commit -m "feat: add OAuth support"
git push origin feature/oauth

# 3. 创建 PR，团队内部审查
# PR 合并到 auth-service 的 main 分支

# 4. 自动同步到 Monorepo（通过 GitHub Actions）
# 或手动触发同步
```

#### Platform 团队的工作

```bash
# 1. 在 Monorepo 工作
cd stock-analysis-platform

# 2. 从各个独立仓库拉取更新
./scripts/sync-from-repos.sh

# 3. 运行集成测试
pnpm test:all

# 4. 如果测试通过，推送到 Monorepo
git push origin main

# 5. 自动同步到各个独立仓库
# (通过 GitHub Actions)

# 6. 更新文档
# 编辑 .kiro/specs/
git commit -m "docs: update API documentation"
git push origin main
```

### 共享代码管理

在混合架构中，共享代码需要发布为 npm 包：

```bash
# 1. 发布共享包到 npm 私有仓库
cd packages/shared-types
npm version patch
npm publish --access restricted

# 2. 在独立仓库中使用
cd ../stock-analysis-auth-service
npm install @stock-platform/shared-types@latest

# 3. 在 Monorepo 中仍然使用 workspace
# package.json:
{
  "dependencies": {
    "@stock-platform/shared-types": "workspace:*"
  }
}
```

### 优势

- ✅ 团队完全独立开发
- ✅ 保留 Monorepo 的全局视图
- ✅ 灵活的发布周期
- ✅ 更快的 CI/CD（在独立仓库）
- ✅ 集成测试在 Monorepo 中进行

### 挑战

- ⚠️ 同步机制需要维护
- ⚠️ 可能出现同步冲突
- ⚠️ 共享代码需要发布为 npm 包
- ⚠️ 文档可能需要在多处更新

### 何时进入下一阶段

- ⚠️ 团队成员 > 30人
- ⚠️ 服务完全独立，很少交互
- ⚠️ 同步机制成为负担
- ⚠️ 不再需要频繁的集成测试
- ⚠️ 考虑开源某些服务


---

## 阶段4：完全 Multi-repo（30+人团队）

### 适用场景

- ✅ 团队规模：30+人
- ✅ 服务完全独立
- ✅ 不同的发布周期
- ✅ 可能开源某些服务
- ✅ 跨服务修改很少

### 架构特点

完全独立的仓库：

```
独立仓库：
├── stock-analysis-auth-service
├── stock-analysis-user-service
├── stock-analysis-analysis-service
├── stock-analysis-worker-service
├── stock-analysis-frontend
├── stock-analysis-shared-types (npm 包)
├── stock-analysis-shared-utils (npm 包)
└── stock-analysis-docs (文档仓库)
```

### 迁移步骤

#### 1. 准备共享包

```bash
# 发布所有共享包到 npm
cd packages/shared-types
npm version 1.0.0
npm publish --access public  # 或 restricted

cd ../shared-utils
npm version 1.0.0
npm publish --access public
```

#### 2. 拆分每个服务

```bash
# 使用 git subtree split 保留历史
cd stock-analysis-platform

# 拆分认证服务
git subtree split --prefix=services/auth-service -b auth-service-split
mkdir ../stock-analysis-auth-service
cd ../stock-analysis-auth-service
git init
git pull ../stock-analysis-platform auth-service-split

# 更新依赖为 npm 包
# package.json:
{
  "dependencies": {
    "@stock-platform/shared-types": "^1.0.0",
    "@stock-platform/shared-utils": "^1.0.0"
  }
}

# 推送到新仓库
git remote add origin https://github.com/yourorg/stock-analysis-auth-service.git
git push -u origin main

# 对其他服务重复此过程
```

#### 3. 迁移文档

```bash
# 创建独立的文档仓库
mkdir stock-analysis-docs
cd stock-analysis-docs
git init

# 复制文档
cp -r ../stock-analysis-platform/.kiro/specs .

# 推送
git add .
git commit -m "docs: initial documentation"
git remote add origin https://github.com/yourorg/stock-analysis-docs.git
git push -u origin main

# 在每个服务中添加文档链接
# README.md:
# 详细文档请参考：https://github.com/yourorg/stock-analysis-docs
```

#### 4. 更新 CI/CD

每个服务需要独立的 CI/CD 配置：

```yaml
# stock-analysis-auth-service/.github/workflows/ci.yml
name: Auth Service CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15-alpine
      redis:
        image: redis:7-alpine
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm test
      - run: npm run build

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: |
          # 部署逻辑
```

### 工作流

```bash
# Auth 团队完全独立工作
cd stock-analysis-auth-service
git checkout -b feature/new-auth
# ... 开发 ...
git commit -m "feat: add new authentication method"
git push origin feature/new-auth
# 创建 PR，审查，合并，部署

# 不需要与其他服务协调
# 不需要同步到 Monorepo
```

### 跨服务协作

当需要跨服务修改时：

```bash
# 1. 更新共享类型
cd stock-analysis-shared-types
# 修改类型定义
npm version minor
npm publish

# 2. 在各个服务中更新依赖
cd stock-analysis-auth-service
npm update @stock-platform/shared-types

cd stock-analysis-frontend
npm update @stock-platform/shared-types

# 3. 各自测试和部署
```

### 优势

- ✅ 团队完全独立
- ✅ 最快的 CI/CD
- ✅ 灵活的发布周期
- ✅ 可以独立开源
- ✅ 细粒度的权限控制

### 挑战

- ⚠️ 跨服务修改需要多个 PR
- ⚠️ 集成测试更复杂
- ⚠️ 文档同步困难
- ⚠️ 共享代码管理复杂
- ⚠️ 版本兼容性问题

### Monorepo 的角色

在阶段4，Monorepo 可以：

**选项A：归档**
```bash
# 将 Monorepo 设为只读
# 作为历史参考
```

**选项B：保留用于集成测试**
```bash
# 定期从各个独立仓库同步
# 运行集成测试
# 不用于日常开发
```

**选项C：完全废弃**
```bash
# 删除 Monorepo
# 完全使用独立仓库
```

---

## 迁移工具和脚本

### 完整的同步脚本

创建 `scripts/repo-sync-manager.sh`：

```bash
#!/bin/bash

# 仓库同步管理器

set -e

# 配置
MONOREPO_PATH="."
ORG="yourorg"
SERVICES=(
  "services/auth-service:stock-analysis-auth-service"
  "services/user-service:stock-analysis-user-service"
  "services/analysis-service:stock-analysis-analysis-service"
  "services/worker-service:stock-analysis-worker-service"
  "frontend-app:stock-analysis-frontend"
)

# 函数：推送到独立仓库
push_to_repos() {
  echo "🚀 Pushing to independent repositories..."
  
  for service in "${SERVICES[@]}"; do
    IFS=':' read -r path repo <<< "$service"
    
    echo "📦 Processing $repo..."
    
    # 分离子目录
    git subtree split --prefix=$path -b temp-$repo
    
    # 推送
    git push https://github.com/$ORG/$repo.git temp-$repo:main --force
    
    # 清理
    git branch -D temp-$repo
    
    echo "✓ $repo pushed"
  done
  
  echo "✅ All services pushed successfully!"
}

# 函数：从独立仓库拉取
pull_from_repos() {
  echo "⬇️  Pulling from independent repositories..."
  
  for service in "${SERVICES[@]}"; do
    IFS=':' read -r path repo <<< "$service"
    
    echo "📥 Processing $repo..."
    
    # 拉取更新
    git subtree pull --prefix=$path \
      https://github.com/$ORG/$repo.git main \
      --squash -m "chore: sync $repo to monorepo"
    
    echo "✓ $repo pulled"
  done
  
  echo "✅ All services pulled successfully!"
}

# 函数：检查同步状态
check_sync_status() {
  echo "🔍 Checking sync status..."
  
  for service in "${SERVICES[@]}"; do
    IFS=':' read -r path repo <<< "$service"
    
    echo "Checking $repo..."
    
    # 获取 Monorepo 中的最新提交
    local_commit=$(git log -1 --format="%H" -- $path)
    
    # 获取独立仓库的最新提交
    remote_commit=$(git ls-remote https://github.com/$ORG/$repo.git HEAD | cut -f1)
    
    if [ "$local_commit" == "$remote_commit" ]; then
      echo "✓ $repo is in sync"
    else
      echo "⚠️  $repo is out of sync"
      echo "   Local:  $local_commit"
      echo "   Remote: $remote_commit"
    fi
  done
}

# 主菜单
case "$1" in
  push)
    push_to_repos
    ;;
  pull)
    pull_from_repos
    ;;
  status)
    check_sync_status
    ;;
  *)
    echo "Usage: $0 {push|pull|status}"
    echo ""
    echo "Commands:"
    echo "  push   - Push changes from monorepo to independent repos"
    echo "  pull   - Pull changes from independent repos to monorepo"
    echo "  status - Check sync status"
    exit 1
    ;;
esac
```

使用方法：

```bash
# 推送到独立仓库
./scripts/repo-sync-manager.sh push

# 从独立仓库拉取
./scripts/repo-sync-manager.sh pull

# 检查同步状态
./scripts/repo-sync-manager.sh status
```

### 冲突解决

当同步出现冲突时：

```bash
# 1. 手动解决冲突
git subtree pull --prefix=services/auth-service auth-remote main

# 如果有冲突
# 2. 解决冲突
git status
# 编辑冲突文件
git add .
git commit -m "chore: resolve sync conflicts"

# 3. 推送
git push origin main
```

---

## 决策矩阵

### 何时选择哪个阶段

| 因素 | 阶段1 | 阶段2 | 阶段3 | 阶段4 |
|------|-------|-------|-------|-------|
| **团队规模** | 1-5人 | 5-15人 | 15-30人 | 30+人 |
| **服务数量** | 任意 | 任意 | 5+ | 10+ |
| **跨服务修改频率** | 高 | 中-高 | 中 | 低 |
| **需要独立发布** | 否 | 否 | 是 | 是 |
| **CI/CD 时间** | < 10分钟 | < 15分钟 | < 10分钟 | < 5分钟 |
| **权限管理需求** | 低 | 中 | 高 | 高 |
| **文档管理** | 统一 | 统一 | 混合 | 分散 |
| **开发复杂度** | 低 | 低 | 中 | 中-高 |
| **维护成本** | 低 | 低 | 中 | 高 |

### 决策流程图

```
开始
  ↓
团队 < 5人？
  ↓ 是
阶段1：纯 Monorepo
  ↓ 否
需要细粒度权限？
  ↓ 是
有 GitHub Enterprise？
  ↓ 是
阶段2：Monorepo + 权限管理
  ↓ 否 或 团队 > 15人
需要团队完全独立？
  ↓ 是
阶段3：混合架构
  ↓
服务完全独立？
  ↓ 是
阶段4：完全 Multi-repo
```


---

## 最佳实践

### 1. 保持服务独立性（关键！）

即使在 Monorepo 中，也要保持每个服务的独立性：

```bash
# ✅ 好的做法
services/auth-service/
├── src/                    # 完整的源代码
├── tests/                  # 完整的测试
├── Dockerfile              # 独立的 Docker 配置
├── package.json            # 独立的依赖
├── tsconfig.json           # 独立的 TypeScript 配置
├── .env.example            # 独立的环境变量
└── README.md               # 独立的文档

# ❌ 避免：依赖根目录配置
services/auth-service/
└── src/
    └── index.ts            # 依赖根目录的配置
```

### 2. 使用共享包而非直接引用

```typescript
// ✅ 好的做法：使用共享包
import { User } from '@stock-platform/shared-types';
import { logger } from '@stock-platform/shared-utils';

// ❌ 避免：直接引用其他服务
import { User } from '../../user-service/src/models/user';
import { getUserById } from '../../user-service/src/services/user.service';
```

### 3. API 优先的服务通信

```typescript
// ✅ 好的做法：通过 API 通信
const response = await fetch('http://user-service/api/users/123');
const user = await response.json();

// ❌ 避免：直接调用其他服务的函数
import { getUserById } from '../user-service/src/services/user.service';
const user = await getUserById(123);
```

### 4. 统一的代码规范

```json
// 所有服务使用相同的 ESLint 和 Prettier 配置
// .eslintrc.json
{
  "extends": ["@stock-platform/eslint-config"],
  "rules": {
    // 统一规则
  }
}
```

### 5. 版本管理策略

```bash
# 使用语义化版本
# 主版本.次版本.修订版本

# 修复 bug
npm version patch  # 1.0.0 -> 1.0.1

# 新功能（向后兼容）
npm version minor  # 1.0.1 -> 1.1.0

# 破坏性变更
npm version major  # 1.1.0 -> 2.0.0
```

### 6. 文档同步策略

```bash
# 阶段1-2：在 Monorepo 中维护文档
.kiro/specs/
├── services/
│   ├── auth-service/
│   └── user-service/
└── frontend-app/

# 阶段3：文档在 Monorepo，自动同步到独立仓库
# 使用 GitHub Actions 同步文档

# 阶段4：独立的文档仓库
stock-analysis-docs/
├── services/
│   ├── auth-service.md
│   └── user-service.md
└── api-contracts/
```

### 7. 环境配置管理

```bash
# 阶段1-2：根目录统一配置
.env.development
.env.staging
.env.production

# 阶段3-4：每个服务独立配置
auth-service/.env.example
user-service/.env.example

# 使用配置管理工具
# - Kubernetes ConfigMaps
# - AWS Parameter Store
# - HashiCorp Vault
```

### 8. CI/CD 优化

```yaml
# 使用路径过滤，只测试变更的服务
on:
  push:
    paths:
      - 'services/auth-service/**'
      - 'packages/shared-types/**'

# 使用缓存加速构建
- uses: actions/cache@v3
  with:
    path: ~/.pnpm-store
    key: ${{ runner.os }}-pnpm-${{ hashFiles('**/pnpm-lock.yaml') }}

# 并行运行测试
jobs:
  test-auth:
    runs-on: ubuntu-latest
  test-user:
    runs-on: ubuntu-latest
  test-frontend:
    runs-on: ubuntu-latest
```

### 9. 数据库迁移管理

```bash
# 每个服务管理自己的数据库迁移
services/auth-service/
├── migrations/
│   ├── 001_create_users.sql
│   ├── 002_add_oauth.sql
│   └── 003_add_mfa.sql
└── package.json
    {
      "scripts": {
        "migrate": "node scripts/migrate.js",
        "migrate:rollback": "node scripts/rollback.js"
      }
    }
```

### 10. 监控和日志

```typescript
// 统一的日志格式
import { logger } from '@stock-platform/shared-utils';

logger.info('User logged in', {
  service: 'auth-service',
  userId: user.id,
  timestamp: new Date().toISOString()
});

// 统一的错误追踪
import { errorTracker } from '@stock-platform/shared-utils';

try {
  // 业务逻辑
} catch (error) {
  errorTracker.captureException(error, {
    service: 'auth-service',
    context: { userId, action: 'login' }
  });
}
```

---

## 常见问题

### Q1: 如何处理共享代码的版本管理？

**阶段1-2（Monorepo）**：
```json
// 使用 workspace 协议，自动同步
{
  "dependencies": {
    "@stock-platform/shared-types": "workspace:*"
  }
}
```

**阶段3（混合架构）**：
```bash
# 在 Monorepo 中开发，定期发布到 npm
cd packages/shared-types
npm version patch
npm publish --access restricted

# 在独立仓库中使用
npm install @stock-platform/shared-types@latest
```

**阶段4（Multi-repo）**：
```json
// 完全使用 npm 包管理
{
  "dependencies": {
    "@stock-platform/shared-types": "^1.2.3"
  }
}

// 使用 Renovate 或 Dependabot 自动更新
```

### Q2: 如何处理跨服务的 API 变更？

```bash
# 1. 使用 API 版本化
/api/v1/auth/login
/api/v2/auth/login

# 2. 在共享类型中定义版本
export interface AuthV1Request {
  username: string;
  password: string;
}

export interface AuthV2Request {
  email: string;
  password: string;
  mfaToken?: string;
}

# 3. 渐进式迁移
# - 先部署新版本 API（v2）
# - 保持旧版本 API（v1）运行
# - 逐步迁移客户端到 v2
# - 废弃 v1
```

### Q3: 如何处理数据库迁移？

```bash
# 每个服务管理自己的数据库
services/auth-service/
├── migrations/
│   ├── 001_create_users.sql
│   └── 002_add_oauth.sql
└── scripts/
    └── migrate.js

# 运行迁移
cd services/auth-service
npm run migrate

# 回滚迁移
npm run migrate:rollback
```

### Q4: 如何处理环境配置？

**阶段1-2**：
```bash
# 根目录统一配置
.env.development
.env.staging
.env.production

# 每个服务读取自己的配置
AUTH_SERVICE_PORT=3001
USER_SERVICE_PORT=3002
```

**阶段3-4**：
```bash
# 每个仓库独立配置
auth-service/.env.example
user-service/.env.example

# 使用配置管理工具
# - Kubernetes ConfigMaps
# - AWS Parameter Store
# - HashiCorp Vault
```

### Q5: 如何回退到上一个阶段？

**从阶段4回退到阶段3**：
```bash
# 1. 重新创建 Monorepo
git init stock-analysis-platform
cd stock-analysis-platform

# 2. 添加各个服务为 subtree
git subtree add --prefix=services/auth-service \
  https://github.com/yourorg/stock-analysis-auth-service.git main

git subtree add --prefix=services/user-service \
  https://github.com/yourorg/stock-analysis-user-service.git main

# 3. 恢复共享包
mkdir -p packages/shared-types
# 从 npm 包恢复代码
```

**从阶段3回退到阶段2**：
```bash
# 1. 停止自动同步
# 删除 .github/workflows/sync-to-repos.yml

# 2. 归档独立仓库
# 在 GitHub 上归档独立仓库

# 3. 恢复 Monorepo 开发
# 所有开发回到 Monorepo
```

### Q6: 如何处理大文件和 Git 历史？

```bash
# 使用 Git LFS 处理大文件
git lfs install
git lfs track "*.pdf"
git lfs track "*.zip"
git lfs track "*.mp4"

# 清理 Git 历史（谨慎使用！）
# 使用 git-filter-repo（推荐）
pip install git-filter-repo
git filter-repo --path-glob '*.log' --invert-paths

# 使用 shallow clone 减少克隆时间
git clone --depth 1 https://github.com/yourorg/repo.git
```

### Q7: 如何处理依赖更新？

```bash
# 使用 Renovate 或 Dependabot 自动更新依赖

# Renovate 配置 (renovate.json)
{
  "extends": ["config:base"],
  "packageRules": [
    {
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true
    }
  ]
}

# Dependabot 配置 (.github/dependabot.yml)
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```

### Q8: 如何处理安全漏洞？

```bash
# 定期扫描依赖
npm audit
pnpm audit

# 自动修复
npm audit fix
pnpm audit --fix

# 使用 Snyk 或 GitHub Security
# 在 CI/CD 中集成安全扫描
```

---

## 总结

### 关键要点

1. **渐进式演进**：不需要一次性切换，可以根据需求逐步演进
2. **保留选择权**：每个阶段都可以停留或回退
3. **自动化工具**：使用脚本和 GitHub Actions 降低迁移成本
4. **团队规模驱动**：主要根据团队规模选择架构
5. **保持独立性**：无论哪个阶段，都要保持服务的独立性

### 推荐路径

对于股票分析平台项目，推荐的演进路径：

```
现在：阶段1（纯 Monorepo）
    ↓ 团队扩大到 5-10人
阶段2（Monorepo + GitHub Enterprise）
    ↓ 团队扩大到 15-20人，需要独立开发
阶段3（混合架构）
    ↓ 团队扩大到 30+人，服务完全独立
阶段4（完全 Multi-repo）
```

### 成功因素

1. **提前规划**：从一开始就保持服务独立性
2. **自动化优先**：使用工具而不是手工操作
3. **文档同步**：确保文档在各个阶段都保持同步
4. **团队沟通**：确保所有团队成员理解当前架构
5. **监控和度量**：持续监控各个阶段的效果

### 下一步行动

1. **立即开始**：按照阶段1实施 Monorepo
2. **保持独立性**：确保每个服务都能独立运行
3. **监控指标**：跟踪团队规模、CI/CD 时间、开发效率
4. **定期评估**：每季度评估是否需要升级到下一阶段

---

**文档版本**: 1.0.0  
**最后更新**: 2024-12-02  
**维护者**: Stock Analysis Platform Team

**相关文档**:
- [Monorepo 设置指南](./MONOREPO_SETUP_GUIDE.md)
- [Monorepo 快速参考](./MONOREPO_QUICK_REFERENCE.md)
- [项目规格文档](./PROJECT_SPECS_SUMMARY.md)


---

## 常见问题

### Q1: 如何处理共享代码的版本管理？

**阶段1-2（Monorepo）**：
```json
// 使用 workspace 协议，自动同步
{
  "dependencies": {
    "@stock-platform/shared-types": "workspace:*"
  }
}
```

**阶段3（混合架构）**：
```bash
# 在 Monorepo 中开发，定期发布到 npm
cd packages/shared-types
npm version patch
npm publish --access restricted

# 在独立仓库中使用
npm install @stock-platform/shared-types@latest
```

**阶段4（Multi-repo）**：
```json
// 完全使用 npm 包管理
{
  "dependencies": {
    "@stock-platform/shared-types": "^1.2.3"
  }
}

// 使用 Renovate 或 Dependabot 自动更新
```

### Q2: 如何处理跨服务的 API 变更？

```bash
# 1. 使用 API 版本化
/api/v1/auth/login
/api/v2/auth/login

# 2. 在共享类型中定义版本
export interface AuthV1Request {
  username: string;
  password: string;
}

export interface AuthV2Request {
  email: string;
  password: string;
  mfaToken?: string;
}

# 3. 渐进式迁移
# - 先部署新版本 API（v2）
# - 保持旧版本 API（v1）运行
# - 逐步迁移客户端到 v2
# - 废弃 v1
```

### Q3: 如何处理数据库迁移？

```bash
# 每个服务管理自己的数据库
services/auth-service/
├── migrations/
│   ├── 001_create_users.sql
│   └── 002_add_oauth.sql
└── scripts/
    └── migrate.js

# 运行迁移
cd services/auth-service
npm run migrate

# 回滚迁移
npm run migrate:rollback
```

### Q4: 如何处理环境配置？

**阶段1-2**：
```bash
# 根目录统一配置
.env.development
.env.staging
.env.production

# 每个服务读取自己的配置
AUTH_SERVICE_PORT=3001
USER_SERVICE_PORT=3002
```

**阶段3-4**：
```bash
# 每个仓库独立配置
auth-service/.env.example
user-service/.env.example

# 使用配置管理工具
# - Kubernetes ConfigMaps
# - AWS Parameter Store
# - HashiCorp Vault
```

### Q5: 如何回退到上一个阶段？

**从阶段4回退到阶段3**：
```bash
# 1. 重新创建 Monorepo
git init stock-analysis-platform
cd stock-analysis-platform

# 2. 添加各个服务为 subtree
git subtree add --prefix=services/auth-service \
  https://github.com/yourorg/stock-analysis-auth-service.git main

git subtree add --prefix=services/user-service \
  https://github.com/yourorg/stock-analysis-user-service.git main

# 3. 恢复共享包
mkdir -p packages/shared-types
# 从 npm 包恢复代码
```

**从阶段3回退到阶段2**：
```bash
# 1. 停止自动同步
# 删除 .github/workflows/sync-to-repos.yml

# 2. 归档独立仓库
# 在 GitHub 上归档独立仓库

# 3. 恢复 Monorepo 开发
# 所有开发回到 Monorepo
```

### Q6: 如何处理大文件和 Git 历史？

```bash
# 使用 Git LFS 处理大文件
git lfs install
git lfs track "*.pdf"
git lfs track "*.zip"
git lfs track "*.mp4"

# 清理 Git 历史（谨慎使用！）
# 使用 git-filter-repo（推荐）
pip install git-filter-repo
git filter-repo --path-glob '*.log' --invert-paths

# 使用 shallow clone 减少克隆时间
git clone --depth 1 https://github.com/yourorg/repo.git
```

### Q7: 如何处理依赖更新？

```bash
# 使用 Renovate 或 Dependabot 自动更新依赖

# Renovate 配置 (renovate.json)
{
  "extends": ["config:base"],
  "packageRules": [
    {
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true
    }
  ]
}

# Dependabot 配置 (.github/dependabot.yml)
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```

### Q8: 如何处理安全漏洞？

```bash
# 定期扫描依赖
npm audit
pnpm audit

# 自动修复
npm audit fix
pnpm audit --fix

# 使用 Snyk 或 GitHub Security
# 在 CI/CD 中集成安全扫描
```

---

## 总结

### 关键要点

1. **渐进式演进**：不需要一次性切换，可以根据需求逐步演进
2. **保留选择权**：每个阶段都可以停留或回退
3. **自动化工具**：使用脚本和 GitHub Actions 降低迁移成本
4. **团队规模驱动**：主要根据团队规模选择架构
5. **保持独立性**：无论哪个阶段，都要保持服务的独立性

### 推荐路径

对于股票分析平台项目，推荐的演进路径：

```
现在：阶段1（纯 Monorepo）
    ↓ 团队扩大到 5-10人
阶段2（Monorepo + GitHub Enterprise）
    ↓ 团队扩大到 15-20人，需要独立开发
阶段3（混合架构）
    ↓ 团队扩大到 30+人，服务完全独立
阶段4（完全 Multi-repo）
```

### 成功因素

1. **提前规划**：从一开始就保持服务独立性
2. **自动化优先**：使用工具而不是手工操作
3. **文档同步**：确保文档在各个阶段都保持同步
4. **团队沟通**：确保所有团队成员理解当前架构
5. **监控和度量**：持续监控各个阶段的效果

### 下一步行动

1. **立即开始**：按照阶段1实施 Monorepo
2. **保持独立性**：确保每个服务都能独立运行
3. **监控指标**：跟踪团队规模、CI/CD 时间、开发效率
4. **定期评估**：每季度评估是否需要升级到下一阶段

---

**文档版本**: 1.0.0  
**最后更新**: 2024-12-02  
**维护者**: Stock Analysis Platform Team

**相关文档**:
- [Monorepo 设置指南](./MONOREPO_SETUP_GUIDE.md)
- [Monorepo 快速参考](./MONOREPO_QUICK_REFERENCE.md)
- [项目规格文档](./PROJECT_SPECS_SUMMARY.md)
