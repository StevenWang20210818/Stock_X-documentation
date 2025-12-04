# Monorepo 快速参考

## 🚀 快速开始

```bash
# 克隆仓库
git clone https://github.com/yourusername/stock-analysis-platform.git
cd stock-analysis-platform

# 安装依赖
pnpm install

# 启动基础设施
pnpm docker:up

# 开发认证服务
pnpm dev:auth

# 开发前端
pnpm dev:frontend
```

## 📦 常用命令

### 开发

```bash
# 启动单个服务
pnpm dev:auth          # 认证服务
pnpm dev:user          # 用户服务
pnpm dev:analysis      # 分析服务
pnpm dev:worker        # 工作服务
pnpm dev:frontend      # 前端应用

# 启动所有服务（并行）
pnpm dev:all

# 启动基础设施（Docker）
pnpm docker:up         # 启动
pnpm docker:down       # 停止
pnpm docker:logs       # 查看日志
```

### 构建和测试

```bash
# 构建所有服务
pnpm build:all

# 测试所有服务
pnpm test:all

# Lint 检查
pnpm lint:all

# 构建特定服务
pnpm --filter auth-service build
pnpm --filter frontend-app build

# 测试特定服务
pnpm --filter auth-service test
```

### 依赖管理

```bash
# 安装依赖到特定服务
pnpm --filter auth-service add express
pnpm --filter frontend-app add react-router-dom

# 安装开发依赖
pnpm --filter auth-service add -D @types/express

# 安装到所有服务
pnpm -r add lodash

# 更新依赖
pnpm update -r --latest

# 检查过时的依赖
pnpm outdated -r
```

### 清理

```bash
# 清理构建产物
pnpm clean

# 清理所有 node_modules
pnpm -r clean
rm -rf node_modules

# 重新安装
pnpm install
```

## 🌿 Git 工作流

### 创建功能分支

```bash
git checkout develop
git pull origin develop
git checkout -b feature/user-authentication
```

### 提交代码

```bash
git add .
git commit -m "feat(auth): implement user login"
git push origin feature/user-authentication
```

### 提交类型

- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档更新
- `style`: 代码格式
- `refactor`: 重构
- `test`: 测试
- `chore`: 构建/工具

### 提交范围

- `auth`: 认证服务
- `user`: 用户服务
- `analysis`: 分析服务
- `worker`: 工作服务
- `frontend`: 前端应用
- `shared`: 共享包
- `infra`: 基础设施

## 📁 项目结构

```
stock-analysis-platform/
├── .kiro/specs/           # 文档
├── services/              # 后端服务
│   ├── auth-service/
│   ├── user-service/
│   ├── analysis-service/
│   └── worker-service/
├── frontend-app/          # 前端应用
├── packages/              # 共享包
│   ├── shared-types/
│   ├── shared-utils/
│   └── shared-config/
└── infrastructure/        # 基础设施
```

## 🔧 配置文件

### pnpm-workspace.yaml

```yaml
packages:
  - 'services/*'
  - 'frontend-app'
  - 'packages/*'
```

### package.json (根目录)

```json
{
  "name": "stock-analysis-platform",
  "private": true,
  "scripts": {
    "dev:auth": "pnpm --filter auth-service dev",
    "dev:all": "pnpm --parallel dev",
    "build:all": "pnpm -r build",
    "test:all": "pnpm -r test"
  }
}
```

## 🐳 Docker 命令

```bash
# 启动所有服务
docker-compose -f infrastructure/docker/docker-compose.yml up -d

# 停止所有服务
docker-compose -f infrastructure/docker/docker-compose.yml down

# 查看日志
docker-compose -f infrastructure/docker/docker-compose.yml logs -f

# 查看特定服务日志
docker-compose -f infrastructure/docker/docker-compose.yml logs -f postgres

# 重启服务
docker-compose -f infrastructure/docker/docker-compose.yml restart
```

## 🔍 调试

### VSCode 调试配置

`.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Auth Service",
      "runtimeExecutable": "pnpm",
      "runtimeArgs": ["--filter", "auth-service", "dev"]
    }
  ]
}
```

## 📚 文档位置

- **中文文档**: `.kiro/specs/zh-CN/`
- **英文文档**: `.kiro/specs/en-US/`
- **Monorepo 指南**: `.kiro/specs/zh-CN/MONOREPO_SETUP_GUIDE.md`

## 🆘 常见问题

### 依赖安装失败

```bash
# 清理并重新安装
rm -rf node_modules
rm pnpm-lock.yaml
pnpm install
```

### 端口被占用

```bash
# 查找占用端口的进程
lsof -i :8001  # 认证服务端口
lsof -i :3000  # 前端端口

# 杀死进程
kill -9 <PID>
```

### Docker 容器无法启动

```bash
# 查看容器状态
docker ps -a

# 查看容器日志
docker logs <container_id>

# 重新构建
docker-compose down
docker-compose up --build
```

## 🔗 有用的链接

- [pnpm 文档](https://pnpm.io/)
- [GitHub 仓库](https://github.com/yourusername/stock-analysis-platform)
- [项目文档](.kiro/specs/zh-CN/)

---

**提示**: 将此文件加入书签，方便快速查找命令！
