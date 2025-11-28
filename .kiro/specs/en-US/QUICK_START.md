# Quick Start Guide - Stock Analysis Platform

## 🚀 Get Started in 5 Minutes

### For Developers Using Kiro

#### Step 1: Choose a Service to Implement

```
✅ Start with Auth Service (foundational)
   └─ .kiro/specs/services/auth-service/

Then implement in order:
2️⃣ User Service
3️⃣ Analysis Service  
4️⃣ Worker Service
```

#### Step 2: Open the Tasks File

```bash
# Example: Starting with Auth Service
Open: .kiro/specs/services/auth-service/tasks.md
```

#### Step 3: Execute First Task

1. Click **"Start task"** next to `1. Project Setup and Configuration`
2. Kiro will automatically:
   - Read requirements.md
   - Read design.md
   - Understand the context
   - Implement the task
   - Create necessary files

#### Step 4: Continue Through Tasks

- Complete tasks in order (they have dependencies)
- Mark tasks complete when done
- Move to next task

---

## 📁 File Navigation

### Understanding the Spec Structure

```
.kiro/specs/
│
├── stock-analysis-platform/          ← Start here for overview
│   ├── requirements.md               ← What the system does
│   ├── design.md                     ← How it's architected
│   └── tasks.md                      ← High-level roadmap
│
└── services/                         ← Detailed service specs
    ├── auth-service/                 ← Implement FIRST
    │   ├── requirements.md           ← 10 requirements
    │   ├── design.md                 ← Node.js + Fastify
    │   └── tasks.md                  ← 14 tasks
    │
    ├── user-service/                 ← Implement SECOND
    │   ├── requirements.md           ← 12 requirements
    │   ├── design.md                 ← Node.js + Fastify
    │   └── tasks.md                  ← 12 tasks
    │
    ├── analysis-service/             ← Implement THIRD
    │   ├── requirements.md           ← 12 requirements
    │   ├── design.md                 ← Python + FastAPI
    │   └── tasks.md                  ← 14 tasks
    │
    └── worker-service/               ← Implement FOURTH
        ├── requirements.md           ← 15 requirements
        ├── design.md                 ← Python + Celery
        └── tasks.md                  ← 13 tasks
```

---

## 🎯 Implementation Order

### Recommended Sequence

#### Week 1-2: Infrastructure + Auth Service

```bash
# 1. Set up infrastructure
Task: stock-analysis-platform/tasks.md → Task 1

# 2. Implement Auth Service
Tasks: services/auth-service/tasks.md → All tasks
```

**Deliverable**: Users can register and login

#### Week 3-4: User Service

```bash
# Implement User Service
Tasks: services/user-service/tasks.md → All tasks
```

**Deliverable**: Users can manage stock portfolios

#### Week 5-6: Analysis Service

```bash
# Implement Analysis Service
Tasks: services/analysis-service/tasks.md → All tasks
```

**Deliverable**: System can coordinate analysis tasks

#### Week 7-8: Worker Service

```bash
# Implement Worker Service
Tasks: services/worker-service/tasks.md → All tasks
```

**Deliverable**: System can fetch and analyze news

#### Week 9-10: Integration & Testing

```bash
# Complete integration
Tasks: stock-analysis-platform/tasks.md → Tasks 11-13
```

**Deliverable**: End-to-end working system

#### Week 11-12: Production Readiness

```bash
# Monitoring, CI/CD, Kubernetes
Tasks: stock-analysis-platform/tasks.md → Tasks 14-16
```

**Deliverable**: Production-ready deployment

---

## 💡 Quick Reference

### Key Technologies

| Component | Technology | Why |
|-----------|-----------|-----|
| Auth Service | Node.js + Express | Familiar, widely used |
| User Service | Node.js + Express | Consistent with Auth |
| Analysis Service | Python + FastAPI | Great for data processing |
| Worker Service | Python + Celery | Mature task queue |
| Database | PostgreSQL 15 | Reliable, feature-rich |
| Cache | Redis 7 | Fast, versatile |
| Queue | RabbitMQ 3 | Reliable message broker |
| Vector DB | ChromaDB | Easy to use, scalable |

### Port Assignments

```
8001 - Auth Service
8002 - User Service
8003 - Analysis Service
5432 - PostgreSQL
6379 - Redis
5672 - RabbitMQ (AMQP)
15672 - RabbitMQ (Management UI)
8000 - ChromaDB
```

### Environment Variables Template

```bash
# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/stockdb

# Redis
REDIS_URL=redis://localhost:6379

# RabbitMQ
RABBITMQ_URL=amqp://guest:guest@localhost:5672//

# JWT
JWT_SECRET=your-secret-key-change-in-production
JWT_REFRESH_SECRET=your-refresh-secret

# External APIs
NEWS_API_KEY=your-newsapi-key
OPENAI_API_KEY=your-openai-key

# ChromaDB
CHROMA_HOST=localhost:8000
```

---

## 🔍 Finding Information

### "I want to know WHAT the system does"

→ Read `requirements.md` files
- Start with `stock-analysis-platform/requirements.md`
- Then read service-specific requirements

### "I want to know HOW it's built"

→ Read `design.md` files
- Architecture diagrams
- Technology choices
- API endpoints
- Data models

### "I want to know WHAT TO DO NEXT"

→ Read `tasks.md` files
- Step-by-step implementation tasks
- Dependencies between tasks
- Requirements traceability

### "I want to understand the big picture"

→ Read `.kiro/specs/README.md`
- Complete overview
- Metrics and targets
- Development workflow

---

## 🛠️ Common Commands

### Start Local Development

```bash
# Start infrastructure
docker-compose up -d postgres redis rabbitmq chroma

# Start Auth Service
cd auth-service && npm run dev

# Start User Service
cd user-service && npm run dev

# Start Analysis Service
cd analysis-service && uvicorn app.main:app --reload

# Start Workers
cd worker-service && celery -A app.celery_app worker --loglevel=info
```

### Run Tests

```bash
# Auth Service
cd auth-service && npm test

# User Service
cd user-service && npm test

# Analysis Service
cd analysis-service && pytest

# Worker Service
cd worker-service && pytest
```

### Check Health

```bash
# Auth Service
curl http://localhost:8001/health

# User Service
curl http://localhost:8002/health

# Analysis Service
curl http://localhost:8003/health

# RabbitMQ
curl http://localhost:15672
```

---

## 📚 Learning Path

### Day 1: Understand the System

1. Read `stock-analysis-platform/requirements.md`
2. Read `stock-analysis-platform/design.md`
3. Review architecture diagrams

### Day 2: Set Up Environment

1. Install Docker and Docker Compose
2. Clone repository
3. Set up environment variables
4. Start infrastructure services

### Day 3-5: Implement Auth Service

1. Read `services/auth-service/requirements.md`
2. Read `services/auth-service/design.md`
3. Execute tasks from `services/auth-service/tasks.md`

### Week 2: Implement User Service

1. Read User Service specs
2. Execute tasks
3. Write integration tests

### Week 3-4: Implement Analysis & Worker Services

1. Read Analysis Service specs
2. Read Worker Service specs
3. Execute tasks
4. Test end-to-end workflows

---

## ❓ FAQ

### Q: Can I implement services in parallel?

**A**: Auth and User services must be sequential. Analysis and Worker can be developed in parallel after User Service is complete.

### Q: Do I need to implement all optional tasks (marked with *)?

**A**: No. Optional tasks (like unit tests) can be skipped for MVP. However, they're recommended for production.

### Q: Can I use different technologies?

**A**: Yes, but you'll need to update the design documents. The specs are flexible but the current tech stack is well-tested.

### Q: How do I handle errors during implementation?

**A**: Each design document has an "Error Handling" section. Follow those patterns. Also check the troubleshooting guides.

### Q: Where do I find API examples?

**A**: Check `ChatGPT_PRD/OpenAI草案.md` for OpenAPI specifications with request/response examples.

---

## 🎓 Next Steps

1. ✅ Read this Quick Start Guide
2. ✅ Review `README.md` for complete overview
3. ✅ Read `stock-analysis-platform/requirements.md`
4. ✅ Set up development environment
5. ✅ Start implementing Auth Service
6. ✅ Follow the implementation roadmap

---

## 📞 Need Help?

- **Requirements questions**: Check `requirements.md` files
- **Design questions**: Check `design.md` files
- **Implementation questions**: Check `tasks.md` files
- **Architecture questions**: Check `stock-analysis-platform/design.md`
- **API questions**: Check `ChatGPT_PRD/OpenAI草案.md`

---

**Ready to start? Open `.kiro/specs/services/auth-service/tasks.md` and click "Start task"!** 🚀
