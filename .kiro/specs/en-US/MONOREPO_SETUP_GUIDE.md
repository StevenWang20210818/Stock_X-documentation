# Monorepo Setup Guide - Stock Analysis Platform

## 📋 Table of Contents

1. [Overview](#overview)
2. [Why Monorepo](#why-monorepo)
3. [Project Structure](#project-structure)
4. [Implementation Steps](#implementation-steps)
5. [Configuration Files](#configuration-files)
6. [Development Workflow](#development-workflow)
7. [CI/CD Configuration](#cicd-configuration)
8. [FAQ](#faq)

---

## Overview

This guide will help you set up a Monorepo (single repository) to manage all services and frontend application for the Stock Analysis Platform.

**Project Components**:
- 4 backend microservices (Node.js + Python)
- 1 frontend application (React)
- Unified documentation system (.kiro/specs)
- Shared infrastructure configuration

**Tech Stack**:
- **Package Manager**: pnpm (recommended) or npm
- **Monorepo Tool**: pnpm workspaces
- **Version Control**: Git + GitHub
- **CI/CD**: GitHub Actions
- **Containerization**: Docker + Docker Compose

---

## Why Monorepo

### ✅ Advantages

1. **Unified Documentation Management**
   - All services share `.kiro/specs` documentation
   - Modify once, sync everywhere
   - Avoid documentation version inconsistencies

2. **Better Development Experience**
   - Clone once, get all code
   - Easy cross-service modifications
   - Shared configuration and tools

3. **Simplified Dependency Management**
   - Share dependencies, reduce duplication
   - Unified version management
   - Reduce disk space usage

4. **Simplified CI/CD**
   - One pipeline manages all services
   - Smart change detection, build only modified services
   - Unified testing and deployment process

5. **Code Reuse**
   - Share type definitions
   - Share utility functions
   - Share configuration files

### ⚠️ Considerations

- Repository will be larger (but not an issue for your project scale)
- Need to configure Monorepo tools
- Team members need to understand Monorepo workflow

---

## Project Structure

```
stock-analysis-platform/
├── .github/
│   └── workflows/              # GitHub Actions CI/CD
│       ├── ci.yml
│       ├── deploy-staging.yml
│       └── deploy-production.yml
├── .kiro/
│   └── specs/                  # Unified documentation system
│       ├── en-US/
│       │   ├── stock-analysis-platform/
│       │   ├── services/
│       │   │   ├── auth-service/
│       │   │   ├── user-service/
│       │   │   ├── analysis-service/
│       │   │   └── worker-service/
│       │   └── frontend-app/
│       └── zh-CN/
│           └── (same structure)
├── services/
│   ├── auth-service/           # Auth Service (Node.js)
│   ├── user-service/           # User Service (Node.js)
│   ├── analysis-service/       # Analysis Service (Python)
│   └── worker-service/         # Worker Service (Python)
├── frontend-app/               # Frontend App (React)
├── packages/                   # Shared packages
│   ├── shared-types/          # Shared TypeScript types
│   ├── shared-utils/          # Shared utility functions
│   └── shared-config/         # Shared configuration
├── infrastructure/             # Infrastructure configuration
│   ├── docker/
│   ├── k8s/
│   └── terraform/
├── scripts/                    # Build and deployment scripts
├── .gitignore
├── pnpm-workspace.yaml        # pnpm workspace config
├── package.json               # Root package.json
└── README.md
```

For detailed structure, see the Chinese version of this guide.

---

## Implementation Steps

### Step 1: Install Required Tools

```bash
# 1. Install Node.js 20 LTS
# Download from https://nodejs.org/

# 2. Install pnpm (recommended)
npm install -g pnpm

# 3. Verify installation
node --version    # Should show v20.x.x
pnpm --version    # Should show 8.x.x or higher

# 4. Install Python 3.11+
python3 --version  # Should show 3.11.x or higher

# 5. Install Docker Desktop
docker --version
docker-compose --version
```

### Step 2: Create Project Directory Structure

```bash
# Create project root
mkdir stock-analysis-platform
cd stock-analysis-platform

# Initialize Git
git init

# Create main directories
mkdir -p services/{auth-service,user-service,analysis-service,worker-service}
mkdir -p frontend-app
mkdir -p packages/{shared-types,shared-utils,shared-config}
mkdir -p infrastructure/{docker,k8s,terraform}
mkdir -p scripts
mkdir -p .github/workflows
```

### Step 3: Configure pnpm Workspace

Create `pnpm-workspace.yaml`:

```yaml
packages:
  - 'services/*'
  - 'frontend-app'
  - 'packages/*'
```

### Step 4: Create Root package.json

```json
{
  "name": "stock-analysis-platform",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev:auth": "pnpm --filter auth-service dev",
    "dev:frontend": "pnpm --filter frontend-app dev",
    "dev:all": "pnpm --parallel dev",
    "build:all": "pnpm -r build",
    "test:all": "pnpm -r test"
  }
}
```

### Step 5-10: Additional Setup

For detailed steps including:
- Creating .gitignore
- Setting up shared packages
- Initializing service directories
- Installing dependencies
- Creating README
- Pushing to GitHub

Please refer to the Chinese version of this guide (`.kiro/specs/zh-CN/MONOREPO_SETUP_GUIDE.md`) which contains complete code examples and configurations.

---

## Development Workflow

### Daily Development

```bash
# Start infrastructure
pnpm docker:up

# Start auth service
pnpm dev:auth

# Start frontend
pnpm dev:frontend
```

### Branch Strategy

```
main (production)
  ↑
develop (development)
  ↑
feature/* (feature branches)
```

### Commit Convention

Use Conventional Commits:

```
<type>(<scope>): <subject>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `chore`: Maintenance

**Scopes**:
- `auth`, `user`, `analysis`, `worker`, `frontend`, `shared`, `infra`

---

## CI/CD Configuration

See `.github/workflows/ci.yml` for complete GitHub Actions configuration.

Key features:
- Smart change detection
- Parallel testing
- Docker image building
- Automated deployment

---

## FAQ

### Q: How to add a new service?

```bash
mkdir services/new-service
cd services/new-service
pnpm init
```

### Q: How to share code between services?

Create a shared package in `packages/` and reference it using `workspace:*` protocol.

### Q: How to update all dependencies?

```bash
pnpm update -r --latest
```

---

## Next Steps

1. ✅ Set up Monorepo following this guide
2. ✅ Push to GitHub
3. ✅ Configure CI/CD
4. 🚀 Start developing auth service
5. 🚀 Develop frontend login feature
6. 🚀 Integration testing

## Resources

- [pnpm Workspaces Documentation](https://pnpm.io/workspaces)
- [Monorepo Best Practices](https://monorepo.tools/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

**Document Version**: 1.0.0  
**Last Updated**: 2025-01-15  
**Maintainer**: Stock Analysis Platform Team
