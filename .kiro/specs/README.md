# Stock Analysis Platform - Project Specifications

## 📚 Documentation Languages / 文档语言

This project provides complete specifications in both English and Chinese.

本项目提供完整的英文和中文规范文档。

---

## 🇺🇸 English Documentation

**Location**: `.kiro/specs/en-US/`

### Quick Start
- [README](./en-US/README.md) - Project Overview
- [QUICK_START](./en-US/QUICK_START.md) - 5-Minute Quick Start Guide
- [PROJECT_SPECS_SUMMARY](./en-US/PROJECT_SPECS_SUMMARY.md) - Complete Project Summary

### Technical Documentation
- [CAPACITY_ANALYSIS](./en-US/CAPACITY_ANALYSIS.md) - Performance & Scalability Analysis
- [FRAMEWORK_UPDATE](./en-US/FRAMEWORK_UPDATE.md) - Fastify → Express Update

### Service Specifications
- [Stock Analysis Platform](./en-US/stock-analysis-platform/) - Overall System Specs
- [Auth Service](./en-US/services/auth-service/) - Authentication Service
- [User Service](./en-US/services/user-service/) - User Management Service
- [Analysis Service](./en-US/services/analysis-service/) - Analysis Coordination Service
- [Worker Service](./en-US/services/worker-service/) - Background Processing Service

---

## 🇨🇳 中文文档

**位置**: `.kiro/specs/zh-CN/`

### 快速开始
- [README](./zh-CN/README.md) - 项目概览
- [快速开始指南](./zh-CN/快速开始指南.md) - 5分钟快速入门
- [文档索引](./zh-CN/文档索引.md) - 完整文档导航
- [翻译说明](./zh-CN/翻译说明.md) - 翻译状态和指南

### 说明
中文文档目前包含核心导航文档。详细技术规范请参考英文文档。

Chinese documentation currently includes core navigation documents. For detailed technical specifications, please refer to English documentation.

---

## 📁 Directory Structure / 目录结构

```
.kiro/specs/
├── README.md                           # This file / 本文件
│
├── en-US/                              # English Documentation / 英文文档
│   ├── README.md
│   ├── QUICK_START.md
│   ├── CAPACITY_ANALYSIS.md
│   ├── FRAMEWORK_UPDATE.md
│   ├── PROJECT_SPECS_SUMMARY.md
│   ├── stock-analysis-platform/
│   │   ├── requirements.md
│   │   ├── design.md
│   │   └── tasks.md
│   └── services/
│       ├── auth-service/
│       ├── user-service/
│       ├── analysis-service/
│       └── worker-service/
│
└── zh-CN/                              # Chinese Documentation / 中文文档
    ├── README.md
    ├── 快速开始指南.md
    ├── 文档索引.md
    └── 翻译说明.md
```

---

## 🚀 Getting Started / 快速开始

### For English Readers

1. Read [en-US/README.md](./en-US/README.md) for project overview
2. Follow [en-US/QUICK_START.md](./en-US/QUICK_START.md) to begin
3. Start implementing from [en-US/services/auth-service/tasks.md](./en-US/services/auth-service/tasks.md)

### 中文读者

1. 阅读 [zh-CN/README.md](./zh-CN/README.md) 了解项目概览
2. 查看 [zh-CN/快速开始指南.md](./zh-CN/快速开始指南.md) 开始使用
3. 使用 [zh-CN/文档索引.md](./zh-CN/文档索引.md) 导航到英文技术文档
4. 从 [en-US/services/auth-service/tasks.md](./en-US/services/auth-service/tasks.md) 开始实施

---

## 📊 Documentation Statistics / 文档统计

### English Documentation / 英文文档
- **Total Documents**: 17 files
- **Requirements**: 61 detailed requirements
- **Acceptance Criteria**: 305 testable criteria
- **Implementation Tasks**: 53 task groups
- **Code Examples**: 50+ examples

### Chinese Documentation / 中文文档
- **Core Navigation**: 4 documents
- **Status**: Core documents completed, technical specs available in English

---

## 🎯 Project Overview / 项目概览

### Architecture / 架构

**Microservices / 微服务**:
1. Auth Service (Node.js + Express) - Authentication / 认证服务
2. User Service (Node.js + Express) - User Management / 用户服务
3. Analysis Service (Python + FastAPI) - Analysis Coordination / 分析服务
4. Worker Service (Python + Celery) - Background Processing / 工作服务

**Infrastructure / 基础设施**:
- PostgreSQL 15 - Database / 数据库
- Redis 7 - Cache / 缓存
- RabbitMQ 3 - Message Queue / 消息队列
- ChromaDB - Vector Database / 向量数据库

---

## 📞 Support / 支持

### English Support
- Check [en-US/README.md](./en-US/README.md) for project overview
- See [en-US/QUICK_START.md](./en-US/QUICK_START.md) for getting started
- Refer to service-specific documentation in `en-US/services/`

### 中文支持
- 查看 [zh-CN/README.md](./zh-CN/README.md) 了解项目
- 参考 [zh-CN/快速开始指南.md](./zh-CN/快速开始指南.md) 开始使用
- 使用 [zh-CN/文档索引.md](./zh-CN/文档索引.md) 查找文档

---

**Last Updated / 最后更新**: 2025-01-15  
**Version / 版本**: 1.0.0  
**Status / 状态**: Ready for Implementation / 准备实施
