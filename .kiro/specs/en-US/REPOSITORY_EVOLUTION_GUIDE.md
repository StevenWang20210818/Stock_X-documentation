# Repository Architecture Evolution Guide

## 📋 Table of Contents

1. [Overview](#overview)
2. [Evolution Path](#evolution-path)
3. [Stage 1: Pure Monorepo (1-5 person team)](#stage-1-pure-monorepo-1-5-person-team)
4. [Stage 2: Monorepo + Permission Management (5-15 person team)](#stage-2-monorepo--permission-management-5-15-person-team)
5. [Stage 3: Hybrid Architecture (15-30 person team)](#stage-3-hybrid-architecture-15-30-person-team)
6. [Stage 4: Full Multi-repo (30+ person team)](#stage-4-full-multi-repo-30-person-team)
7. [Migration Tools and Scripts](#migration-tools-and-scripts)
8. [Decision Matrix](#decision-matrix)
9. [Best Practices](#best-practices)

---

## Overview

This guide describes the evolution strategy for the stock analysis platform repository architecture, providing a progressive evolution path from small team Monorepo to large team Multi-repo.

### Core Principles

1. **Progressive Evolution**: Adjust gradually based on team size and requirements
2. **Maintain Flexibility**: Each stage can be reverted or maintained
3. **Minimize Risk**: Avoid one-time large-scale refactoring
4. **Maintain Independence**: Keep service independence even in Monorepo

### Evolution Triggers

- Team size expansion
- Service complexity increase
- Need for finer-grained permission control
- Different release cycles for services
- Changes in cross-team collaboration patterns

---

## Evolution Path

```
Stage 1: Pure Monorepo
    ↓ (Team > 5 people)
Stage 2: Monorepo + Permission Management
    ↓ (Team > 15 people)
Stage 3: Hybrid Architecture (Monorepo + Mirror Repos)
    ↓ (Team > 30 people or fully independent services)
Stage 4: Full Multi-repo
```

Each stage is optional and can be maintained at any stage based on actual conditions.

---

## Stage 1: Pure Monorepo (1-5 person team)

### Applicable Scenarios

- ✅ Team size: 1-5 people
- ✅ Early project stage, rapid iteration
- ✅ Frequent cross-service collaboration
- ✅ Need unified documentation management
- ✅ Significant shared code

### Architecture Characteristics

```
stock-analysis-platform/ (single repository)
├── .kiro/specs/              # Unified documentation
├── services/
│   ├── auth-service/
│   ├── user-service/
│   ├── analysis-service/
│   └── worker-service/
├── frontend-app/
├── packages/                 # Shared packages
└── infrastructure/
```

### Advantages

- 🚀 Fast development speed
- 📚 Unified documentation management
- 🔄 Easy cross-service modifications
- 🧪 Simple integration testing
- 📦 Simple dependency management

### Workflow

```bash
# Clone repository
git clone https://github.com/yourorg/stock-analysis-platform.git

# Install dependencies
pnpm install

# Develop any service
pnpm dev:auth
pnpm dev:frontend

# Commit changes to multiple services at once
git add services/auth-service frontend-app
git commit -m "feat: implement user authentication"
```

### When to Move to Next Stage

- ⚠️ Team members > 5 people
- ⚠️ Dedicated teams for different services
- ⚠️ Need for finer-grained code review
- ⚠️ CI/CD time too long

### Implementation Guide

Reference: `.kiro/specs/en-US/MONOREPO_SETUP_GUIDE.md`

---

## Stage 2: Monorepo + Permission Management (5-15 person team)

### Applicable Scenarios

- ✅ Team size: 5-15 people
- ✅ Dedicated teams for different services
- ✅ Need code review and permission control
- ✅ Still need cross-service collaboration
- ✅ Using GitHub Enterprise or similar platform

### Architecture Characteristics

Maintain Monorepo structure but add permission management:

```
stock-analysis-platform/ (single repository + permission control)
├── .github/
│   ├── CODEOWNERS           # Code owners configuration
│   └── workflows/           # Path-filtered CI/CD
├── .kiro/specs/
├── services/
│   ├── auth-service/        # @org/auth-team
│   ├── user-service/        # @org/user-team
│   ├── analysis-service/    # @org/data-team
│   └── worker-service/      # @org/data-team
├── frontend-app/            # @org/frontend-team
└── packages/                # @org/platform-leads
```

### Configure CODEOWNERS

Create `.github/CODEOWNERS`:

```bash
# Global owners
* @org/platform-leads

# Auth service
/services/auth-service/ @org/auth-team
/services/auth-service/src/security/ @org/security-team

# User service
/services/user-service/ @org/user-team

# Analysis service
/services/analysis-service/ @org/data-team

# Worker service
/services/worker-service/ @org/data-team

# Frontend app
/frontend-app/ @org/frontend-team

# Shared packages (require multi-team review)
/packages/ @org/platform-leads

# Infrastructure
/infrastructure/ @org/devops-team

# Documentation
/.kiro/specs/ @org/tech-writers @org/platform-leads
```

### Configure Branch Protection Rules

Set up in GitHub:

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

### Smart CI/CD Configuration

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [main, develop]

jobs:
  # Detect changes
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

  # Only test changed services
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

### Team Organization Structure

```
Organization: stock-analysis-platform
├── Teams:
│   ├── platform-leads (Admin)
│   │   └── Global administrators
│   ├── auth-team (Write)
│   │   └── Responsible for auth service
│   ├── user-team (Write)
│   │   └── Responsible for user service
│   ├── data-team (Write)
│   │   └── Responsible for analysis and worker services
│   ├── frontend-team (Write)
│   │   └── Responsible for frontend app
│   ├── security-team (Read + Required Reviewer)
│   │   └── Security review
│   └── devops-team (Write)
│       └── Infrastructure and CI/CD
```

### Workflow Example

```bash
# Frontend developer modifies frontend code
git checkout -b feature/login-ui
# Modify frontend-app/
git commit -m "feat(frontend): add login UI"
git push origin feature/login-ui

# GitHub automatically triggers:
# 1. CODEOWNERS check → requires @org/frontend-team review
# 2. CI/CD → only runs frontend-tests
# 3. Branch protection → requires 1 reviewer approval

# Frontend developer modifies auth service API
git checkout -b fix/auth-endpoint
# Modify services/auth-service/
git commit -m "fix(auth): update login endpoint"
git push origin fix/auth-endpoint

# GitHub automatically triggers:
# 1. CODEOWNERS check → requires @org/auth-team and @org/security-team review
# 2. CI/CD → runs auth-service-tests
# 3. Branch protection → requires 2 reviewer approvals
```

### Advantages

- ✅ Retain all advantages of Monorepo
- ✅ Fine-grained permission control
- ✅ Smart CI/CD (only test changed services)
- ✅ Enforced code review process
- ✅ Enhanced team independence

### When to Move to Next Stage

- ⚠️ Team members > 15 people
- ⚠️ Different teams have different work rhythms
- ⚠️ CI/CD still too slow
- ⚠️ Teams want completely independent repositories
- ⚠️ Need different release cycles

---

## Stage 3: Hybrid Architecture (15-30 person team)

### Applicable Scenarios

- ✅ Team size: 15-30 people
- ✅ Multiple independent teams
- ✅ Need team independence
- ✅ But still need global view and integration testing
- ✅ Need flexible release cycles

### Architecture Characteristics

**Keep Monorepo as main repository + Create mirror repositories for team development**

```
Main Repository (Platform team maintains):
stock-analysis-platform (Monorepo)
    ↓ Auto sync
    ├─→ stock-analysis-auth-service (Auth team)
    ├─→ stock-analysis-user-service (User team)
    ├─→ stock-analysis-analysis-service (Data team)
    ├─→ stock-analysis-worker-service (Data team)
    └─→ stock-analysis-frontend (Frontend team)
```

### Sync Strategies

#### Method 1: Git Subtree (Recommended)

```bash
# Set up remote repositories in Monorepo
git remote add auth-remote https://github.com/yourorg/stock-analysis-auth-service.git
git remote add frontend-remote https://github.com/yourorg/stock-analysis-frontend.git

# Push to independent repositories
git subtree push --prefix=services/auth-service auth-remote main
git subtree push --prefix=frontend-app frontend-remote main

# Pull updates from independent repositories
git subtree pull --prefix=services/auth-service auth-remote main
git subtree pull --prefix=frontend-app frontend-remote main
```

#### Method 2: Automated Sync Scripts

Create `scripts/sync-to-repos.sh`:

```bash
#!/bin/bash

# Sync from Monorepo to independent repositories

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
  
  # Use git subtree split
  git subtree split --prefix=$path -b temp-$repo
  
  # Push to independent repository
  git push https://github.com/yourorg/$repo.git temp-$repo:main --force
  
  # Clean up temporary branch
  git branch -D temp-$repo
  
  echo "✓ $repo synced"
done

echo "All services synced successfully!"
```

Create `scripts/sync-from-repos.sh`:

```bash
#!/bin/bash

# Sync from independent repositories back to Monorepo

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
  
  # Pull from independent repository
  git subtree pull --prefix=$path \
    https://github.com/yourorg/$repo.git main \
    --squash -m "chore: sync $repo to monorepo"
  
  echo "✓ $path updated"
done

echo "All services synced from independent repos!"
```

#### Method 3: GitHub Actions Auto Sync

Create `.github/workflows/sync-to-repos.yml`:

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

### Workflow

#### Auth Team's Daily Work

```bash
# 1. Work in independent repository
git clone https://github.com/yourorg/stock-analysis-auth-service.git
cd stock-analysis-auth-service

# 2. Develop new feature
git checkout -b feature/oauth
# ... development ...
git commit -m "feat: add OAuth support"
git push origin feature/oauth

# 3. Create PR, team internal review
# PR merged to auth-service's main branch

# 4. Auto sync to Monorepo (via GitHub Actions)
# Or manually trigger sync
```

#### Platform Team's Work

```bash
# 1. Work in Monorepo
cd stock-analysis-platform

# 2. Pull updates from independent repositories
./scripts/sync-from-repos.sh

# 3. Run integration tests
pnpm test:all

# 4. If tests pass, push to Monorepo
git push origin main

# 5. Auto sync to independent repositories
# (via GitHub Actions)

# 6. Update documentation
# Edit .kiro/specs/
git commit -m "docs: update API documentation"
git push origin main
```

### Shared Code Management

In hybrid architecture, shared code needs to be published as npm packages:

```bash
# 1. Publish shared packages to npm private registry
cd packages/shared-types
npm version patch
npm publish --access restricted

# 2. Use in independent repositories
cd ../stock-analysis-auth-service
npm install @stock-platform/shared-types@latest

# 3. Still use workspace in Monorepo
# package.json:
{
  "dependencies": {
    "@stock-platform/shared-types": "workspace:*"
  }
}
```

### Advantages

- ✅ Teams develop completely independently
- ✅ Retain Monorepo's global view
- ✅ Flexible release cycles
- ✅ Faster CI/CD (in independent repositories)
- ✅ Integration testing in Monorepo

### Challenges

- ⚠️ Sync mechanism needs maintenance
- ⚠️ Possible sync conflicts
- ⚠️ Shared code needs to be published as npm packages
- ⚠️ Documentation may need updates in multiple places

### When to Move to Next Stage

- ⚠️ Team members > 30 people
- ⚠️ Services completely independent, rarely interact
- ⚠️ Sync mechanism becomes a burden
- ⚠️ No longer need frequent integration testing
- ⚠️ Consider open-sourcing some services

---

## Stage 4: Full Multi-repo (30+ person team)

### Applicable Scenarios

- ✅ Team size: 30+ people
- ✅ Services completely independent
- ✅ Different release cycles
- ✅ May open-source some services
- ✅ Cross-service modifications are rare

### Architecture Characteristics

Completely independent repositories:

```
Independent repositories:
├── stock-analysis-auth-service
├── stock-analysis-user-service
├── stock-analysis-analysis-service
├── stock-analysis-worker-service
├── stock-analysis-frontend
├── stock-analysis-shared-types (npm package)
├── stock-analysis-shared-utils (npm package)
└── stock-analysis-docs (documentation repository)
```

### Migration Steps

#### 1. Prepare Shared Packages

```bash
# Publish all shared packages to npm
cd packages/shared-types
npm version 1.0.0
npm publish --access public  # or restricted

cd ../shared-utils
npm version 1.0.0
npm publish --access public
```

#### 2. Split Each Service

```bash
# Use git subtree split to preserve history
cd stock-analysis-platform

# Split auth service
git subtree split --prefix=services/auth-service -b auth-service-split
mkdir ../stock-analysis-auth-service
cd ../stock-analysis-auth-service
git init
git pull ../stock-analysis-platform auth-service-split

# Update dependencies to npm packages
# package.json:
{
  "dependencies": {
    "@stock-platform/shared-types": "^1.0.0",
    "@stock-platform/shared-utils": "^1.0.0"
  }
}

# Push to new repository
git remote add origin https://github.com/yourorg/stock-analysis-auth-service.git
git push -u origin main

# Repeat for other services
```

#### 3. Migrate Documentation

```bash
# Create independent documentation repository
mkdir stock-analysis-docs
cd stock-analysis-docs
git init

# Copy documentation
cp -r ../stock-analysis-platform/.kiro/specs .

# Push
git add .
git commit -m "docs: initial documentation"
git remote add origin https://github.com/yourorg/stock-analysis-docs.git
git push -u origin main

# Add documentation links in each service
# README.md:
# For detailed documentation, see: https://github.com/yourorg/stock-analysis-docs
```

#### 4. Update CI/CD

Each service needs independent CI/CD configuration:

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
          # Deployment logic
```

### Workflow

```bash
# Auth team works completely independently
cd stock-analysis-auth-service
git checkout -b feature/new-auth
# ... development ...
git commit -m "feat: add new authentication method"
git push origin feature/new-auth
# Create PR, review, merge, deploy

# No need to coordinate with other services
# No need to sync to Monorepo
```

### Cross-Service Collaboration

When cross-service modifications are needed:

```bash
# 1. Update shared types
cd stock-analysis-shared-types
# Modify type definitions
npm version minor
npm publish

# 2. Update dependencies in each service
cd stock-analysis-auth-service
npm update @stock-platform/shared-types

cd stock-analysis-frontend
npm update @stock-platform/shared-types

# 3. Test and deploy separately
```

### Advantages

- ✅ Teams completely independent
- ✅ Fastest CI/CD
- ✅ Flexible release cycles
- ✅ Can independently open-source
- ✅ Fine-grained permission control

### Challenges

- ⚠️ Cross-service modifications require multiple PRs
- ⚠️ Integration testing more complex
- ⚠️ Documentation synchronization difficult
- ⚠️ Shared code management complex
- ⚠️ Version compatibility issues

### Monorepo's Role

In Stage 4, Monorepo can:

**Option A: Archive**

```bash
# Set Monorepo as read-only
# Keep as historical reference
```

**Option B: Keep for Integration Testing**

```bash
# Periodically sync from independent repositories
# Run integration tests
# Not used for daily development
```

**Option C: Completely Deprecate**

```bash
# Delete Monorepo
# Use independent repositories exclusively
```

---

## Migration Tools and Scripts

### Complete Sync Script

Create `scripts/repo-sync-manager.sh`:

```bash
#!/bin/bash

# Repository sync manager

set -e

# Configuration
MONOREPO_PATH="."
ORG="yourorg"
SERVICES=(
  "services/auth-service:stock-analysis-auth-service"
  "services/user-service:stock-analysis-user-service"
  "services/analysis-service:stock-analysis-analysis-service"
  "services/worker-service:stock-analysis-worker-service"
  "frontend-app:stock-analysis-frontend"
)

# Function: Push to independent repositories
push_to_repos() {
  echo "🚀 Pushing to independent repositories..."
  
  for service in "${SERVICES[@]}"; do
    IFS=':' read -r path repo <<< "$service"
    
    echo "📦 Processing $repo..."
    
    # Split subdirectory
    git subtree split --prefix=$path -b temp-$repo
    
    # Push
    git push https://github.com/$ORG/$repo.git temp-$repo:main --force
    
    # Clean up
    git branch -D temp-$repo
    
    echo "✓ $repo pushed"
  done
  
  echo "✅ All services pushed successfully!"
}

# Function: Pull from independent repositories
pull_from_repos() {
  echo "⬇️  Pulling from independent repositories..."
  
  for service in "${SERVICES[@]}"; do
    IFS=':' read -r path repo <<< "$service"
    
    echo "📥 Processing $repo..."
    
    # Pull updates
    git subtree pull --prefix=$path \
      https://github.com/$ORG/$repo.git main \
      --squash -m "chore: sync $repo to monorepo"
    
    echo "✓ $repo pulled"
  done
  
  echo "✅ All services pulled successfully!"
}

# Function: Check sync status
check_sync_status() {
  echo "🔍 Checking sync status..."
  
  for service in "${SERVICES[@]}"; do
    IFS=':' read -r path repo <<< "$service"
    
    echo "Checking $repo..."
    
    # Get latest commit in Monorepo
    local_commit=$(git log -1 --format="%H" -- $path)
    
    # Get latest commit in independent repository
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

# Main menu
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

Usage:

```bash
# Push to independent repositories
./scripts/repo-sync-manager.sh push

# Pull from independent repositories
./scripts/repo-sync-manager.sh pull

# Check sync status
./scripts/repo-sync-manager.sh status
```

### Conflict Resolution

When sync conflicts occur:

```bash
# 1. Manually resolve conflicts
git subtree pull --prefix=services/auth-service auth-remote main

# If conflicts occur
# 2. Resolve conflicts
git status
# Edit conflicting files
git add .
git commit -m "chore: resolve sync conflicts"

# 3. Push
git push origin main
```

---

## Decision Matrix

### When to Choose Which Stage

| Factor | Stage 1 | Stage 2 | Stage 3 | Stage 4 |
|--------|---------|---------|---------|---------|
| **Team Size** | 1-5 people | 5-15 people | 15-30 people | 30+ people |
| **Service Count** | Any | Any | 5+ | 10+ |
| **Cross-Service Modification Frequency** | High | Medium-High | Medium | Low |
| **Need Independent Release** | No | No | Yes | Yes |
| **CI/CD Time** | < 10 min | < 15 min | < 10 min | < 5 min |
| **Permission Management Needs** | Low | Medium | High | High |
| **Documentation Management** | Unified | Unified | Mixed | Distributed |
| **Development Complexity** | Low | Low | Medium | Medium-High |
| **Maintenance Cost** | Low | Low | Medium | High |

### Decision Flow Chart

```
Start
  ↓
Team < 5 people?
  ↓ Yes
Stage 1: Pure Monorepo
  ↓ No
Need fine-grained permissions?
  ↓ Yes
Have GitHub Enterprise?
  ↓ Yes
Stage 2: Monorepo + Permission Management
  ↓ No or Team > 15 people
Need team complete independence?
  ↓ Yes
Stage 3: Hybrid Architecture
  ↓
Services completely independent?
  ↓ Yes
Stage 4: Full Multi-repo
```

---

## Best Practices

### 1. Maintain Service Independence (Critical!)

Even in Monorepo, maintain independence for each service:

```bash
# ✅ Good practice
services/auth-service/
├── src/                    # Complete source code
├── tests/                  # Complete tests
├── Dockerfile              # Independent Docker config
├── package.json            # Independent dependencies
├── tsconfig.json           # Independent TypeScript config
├── .env.example            # Independent environment variables
└── README.md               # Independent documentation

# ❌ Avoid: Depending on root directory config
services/auth-service/
└── src/
    └── index.ts            # Depends on root directory config
```

### 2. Use Shared Packages Instead of Direct References

```typescript
// ✅ Good practice: Use shared packages
import { User } from '@stock-platform/shared-types';
import { logger } from '@stock-platform/shared-utils';

// ❌ Avoid: Direct reference to other services
import { User } from '../../user-service/src/models/user';
import { getUserById } from '../../user-service/src/services/user.service';
```

### 3. API-First Service Communication

```typescript
// ✅ Good practice: Communicate via API
const response = await fetch('http://user-service/api/users/123');
const user = await response.json();

// ❌ Avoid: Direct function calls to other services
import { getUserById } from '../user-service/src/services/user.service';
const user = await getUserById(123);
```

### 4. Unified Code Standards

```json
// All services use the same ESLint and Prettier config
// .eslintrc.json
{
  "extends": ["@stock-platform/eslint-config"],
  "rules": {
    // Unified rules
  }
}
```

### 5. Version Management Strategy

```bash
# Use semantic versioning
# Major.Minor.Patch

# Bug fix
npm version patch  # 1.0.0 -> 1.0.1

# New feature (backward compatible)
npm version minor  # 1.0.1 -> 1.1.0

# Breaking change
npm version major  # 1.1.0 -> 2.0.0
```

### 6. Documentation Sync Strategy

```bash
# Stage 1-2: Maintain documentation in Monorepo
.kiro/specs/
├── services/
│   ├── auth-service/
│   └── user-service/
└── frontend-app/

# Stage 3: Documentation in Monorepo, auto-sync to independent repos
# Use GitHub Actions to sync documentation

# Stage 4: Independent documentation repository
stock-analysis-docs/
├── services/
│   ├── auth-service.md
│   └── user-service.md
└── api-contracts/
```

### 7. Environment Configuration Management

```bash
# Stage 1-2: Unified config in root directory
.env.development
.env.staging
.env.production

# Stage 3-4: Independent config for each service
auth-service/.env.example
user-service/.env.example

# Use configuration management tools
# - Kubernetes ConfigMaps
# - AWS Parameter Store
# - HashiCorp Vault
```

### 8. CI/CD Optimization

```yaml
# Use path filtering to only test changed services
on:
  push:
    paths:
      - 'services/auth-service/**'
      - 'packages/shared-types/**'

# Use caching to speed up builds
- uses: actions/cache@v3
  with:
    path: ~/.pnpm-store
    key: ${{ runner.os }}-pnpm-${{ hashFiles('**/pnpm-lock.yaml') }}

# Run tests in parallel
jobs:
  test-auth:
    runs-on: ubuntu-latest
  test-user:
    runs-on: ubuntu-latest
  test-frontend:
    runs-on: ubuntu-latest
```

### 9. Database Migration Management

```bash
# Each service manages its own database migrations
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

### 10. Monitoring and Logging

```typescript
// Unified log format
import { logger } from '@stock-platform/shared-utils';

logger.info('User logged in', {
  service: 'auth-service',
  userId: user.id,
  timestamp: new Date().toISOString()
});

// Unified error tracking
import { errorTracker } from '@stock-platform/shared-utils';

try {
  // Business logic
} catch (error) {
  errorTracker.captureException(error, {
    service: 'auth-service',
    context: { userId, action: 'login' }
  });
}
```

---

## Frequently Asked Questions

### Q1: How to handle shared code version management?

**Stage 1-2 (Monorepo)**:
```json
// Use workspace protocol, auto sync
{
  "dependencies": {
    "@stock-platform/shared-types": "workspace:*"
  }
}
```

**Stage 3 (Hybrid Architecture)**:
```bash
# Develop in Monorepo, periodically publish to npm
cd packages/shared-types
npm version patch
npm publish --access restricted

# Use in independent repositories
npm install @stock-platform/shared-types@latest
```

**Stage 4 (Multi-repo)**:
```json
// Fully use npm package management
{
  "dependencies": {
    "@stock-platform/shared-types": "^1.2.3"
  }
}

// Use Renovate or Dependabot for automatic updates
```

### Q2: How to handle cross-service API changes?

```bash
# 1. Use API versioning
/api/v1/auth/login
/api/v2/auth/login

# 2. Define versions in shared types
export interface AuthV1Request {
  username: string;
  password: string;
}

export interface AuthV2Request {
  email: string;
  password: string;
  mfaToken?: string;
}

# 3. Progressive migration
# - Deploy new version API (v2) first
# - Keep old version API (v1) running
# - Gradually migrate clients to v2
# - Deprecate v1
```

### Q3: How to handle database migrations?

```bash
# Each service manages its own database
services/auth-service/
├── migrations/
│   ├── 001_create_users.sql
│   └── 002_add_oauth.sql
└── scripts/
    └── migrate.js

# Run migrations
cd services/auth-service
npm run migrate

# Rollback migrations
npm run migrate:rollback
```

### Q4: How to handle environment configuration?

**Stage 1-2**:
```bash
# Unified config in root directory
.env.development
.env.staging
.env.production

# Each service reads its own config
AUTH_SERVICE_PORT=3001
USER_SERVICE_PORT=3002
```

**Stage 3-4**:
```bash
# Independent config for each repository
auth-service/.env.example
user-service/.env.example

# Use configuration management tools
# - Kubernetes ConfigMaps
# - AWS Parameter Store
# - HashiCorp Vault
```

### Q5: How to rollback to previous stage?

**From Stage 4 to Stage 3**:
```bash
# 1. Recreate Monorepo
git init stock-analysis-platform
cd stock-analysis-platform

# 2. Add each service as subtree
git subtree add --prefix=services/auth-service \
  https://github.com/yourorg/stock-analysis-auth-service.git main

git subtree add --prefix=services/user-service \
  https://github.com/yourorg/stock-analysis-user-service.git main

# 3. Restore shared packages
mkdir -p packages/shared-types
# Restore code from npm packages
```

**From Stage 3 to Stage 2**:
```bash
# 1. Stop auto sync
# Delete .github/workflows/sync-to-repos.yml

# 2. Archive independent repositories
# Archive independent repositories on GitHub

# 3. Resume Monorepo development
# All development back to Monorepo
```

### Q6: How to handle large files and Git history?

```bash
# Use Git LFS for large files
git lfs install
git lfs track "*.pdf"
git lfs track "*.zip"
git lfs track "*.mp4"

# Clean Git history (use with caution!)
# Use git-filter-repo (recommended)
pip install git-filter-repo
git filter-repo --path-glob '*.log' --invert-paths

# Use shallow clone to reduce clone time
git clone --depth 1 https://github.com/yourorg/repo.git
```

### Q7: How to handle dependency updates?

```bash
# Use Renovate or Dependabot for automatic updates

# Renovate config (renovate.json)
{
  "extends": ["config:base"],
  "packageRules": [
    {
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true
    }
  ]
}

# Dependabot config (.github/dependabot.yml)
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```

### Q8: How to handle security vulnerabilities?

```bash
# Regularly scan dependencies
npm audit
pnpm audit

# Auto fix
npm audit fix
pnpm audit --fix

# Use Snyk or GitHub Security
# Integrate security scanning in CI/CD
```

---

## Summary

### Key Points

1. **Progressive Evolution**: No need for one-time switch, can evolve gradually based on needs
2. **Maintain Options**: Each stage can be maintained or rolled back
3. **Automation Tools**: Use scripts and GitHub Actions to reduce migration costs
4. **Team Size Driven**: Mainly choose architecture based on team size
5. **Maintain Independence**: Maintain service independence regardless of stage

### Recommended Path

For the stock analysis platform project, recommended evolution path:

```
Now: Stage 1 (Pure Monorepo)
    ↓ Team grows to 5-10 people
Stage 2 (Monorepo + GitHub Enterprise)
    ↓ Team grows to 15-20 people, need independent development
Stage 3 (Hybrid Architecture)
    ↓ Team grows to 30+ people, services completely independent
Stage 4 (Full Multi-repo)
```

### Success Factors

1. **Plan Ahead**: Maintain service independence from the start
2. **Automation First**: Use tools instead of manual operations
3. **Documentation Sync**: Ensure documentation stays in sync across stages
4. **Team Communication**: Ensure all team members understand current architecture
5. **Monitor and Measure**: Continuously monitor effectiveness of each stage

### Next Steps

1. **Start Immediately**: Implement Monorepo according to Stage 1
2. **Maintain Independence**: Ensure each service can run independently
3. **Monitor Metrics**: Track team size, CI/CD time, development efficiency
4. **Regular Evaluation**: Evaluate quarterly whether to upgrade to next stage

---

**Document Version**: 1.0.0  
**Last Updated**: 2024-12-02  
**Maintainer**: Stock Analysis Platform Team

**Related Documents**:
- [Monorepo Setup Guide](./MONOREPO_SETUP_GUIDE.md)
- [Monorepo Quick Reference](./MONOREPO_QUICK_REFERENCE.md)
- [Project Specs Summary](./PROJECT_SPECS_SUMMARY.md)
