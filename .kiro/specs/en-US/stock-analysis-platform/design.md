# Design Document - Stock Analysis Platform

## Overview

The Stock Analysis Platform is a microservices-based system designed to provide automated stock news analysis and sentiment tracking for multiple users. The architecture prioritizes scalability, reliability, and maintainability through service decomposition, asynchronous task processing, and efficient data storage strategies.

The system consists of four core microservices (Auth, User, Analysis, Worker) supported by infrastructure components (PostgreSQL, Redis, RabbitMQ, ChromaDB) and is designed to scale from local development on a Mac mini to cloud deployment supporting thousands of users.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│                    (React SPA + CDN)                             │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│                   (Traefik / NGINX)                              │
└─────┬──────────────┬──────────────┬──────────────┬──────────────┘
      │              │              │              │
      ▼              ▼              ▼              ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐
│   Auth   │  │   User   │  │ Analysis │  │  Worker Pool     │
│ Service  │  │ Service  │  │ Service  │  │  (Celery)        │
│ (Node)   │  │ (Node)   │  │ (FastAPI)│  │  (Python)        │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────────────┘
     │             │             │             │
     └─────────────┴─────────────┴─────────────┘
                   │
     ┌─────────────┼─────────────┬─────────────┐
     │             │             │             │
     ▼             ▼             ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│PostgreSQL│  │  Redis   │  │ RabbitMQ │  │ ChromaDB │
│          │  │ (Cache)  │  │ (Queue)  │  │ (Vector) │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
```

### Service Communication Patterns

1. **Synchronous (REST API)**
   - Client → API Gateway → Services
   - Service-to-service authentication via JWT validation

2. **Asynchronous (Message Queue)**
   - Analysis Service → RabbitMQ → Worker Pool
   - Event-driven task processing with retry logic

3. **Data Access**
   - All services → PostgreSQL (with connection pooling)
   - Services → Redis (for caching and session management)
   - Workers → ChromaDB (for vector operations)

## Components and Interfaces

### 1. Auth Service (Node.js + Express/Fastify)

**Responsibilities:**
- User registration and authentication
- JWT token generation and validation
- Refresh token management
- Password hashing and verification

**Key Endpoints:**
```
POST   /auth/register          - Create new user account
POST   /auth/login             - Authenticate and issue tokens
POST   /auth/refresh           - Refresh access token
POST   /auth/logout            - Invalidate refresh token
GET    /auth/me                - Get current user profile
GET    /auth/health            - Health check endpoint
```

**Dependencies:**
- PostgreSQL: User credentials storage
- Redis: Token blacklist and rate limiting
- bcrypt: Password hashing
- jsonwebtoken: JWT operations

**Configuration:**
```typescript
{
  JWT_SECRET: string,
  JWT_ACCESS_EXPIRY: string,    // e.g., "15m"
  JWT_REFRESH_EXPIRY: string,   // e.g., "7d"
  BCRYPT_ROUNDS: number,        // e.g., 10
  DATABASE_URL: string,
  REDIS_URL: string
}
```

### 2. User Service (Node.js + Express/Fastify)

**Responsibilities:**
- User profile management
- Stock portfolio (watchlist) management
- User quota tracking
- Report history retrieval

**Key Endpoints:**
```
GET    /user/profile           - Get user profile and quotas
PATCH  /user/profile           - Update user preferences
GET    /user/stocks            - List user's stock portfolio
POST   /user/stocks            - Add stocks to portfolio
DELETE /user/stocks/:symbol    - Remove stock from portfolio
GET    /user/reports           - Get report history
GET    /user/reports/:date     - Get specific date report
GET    /user/health            - Health check endpoint
```

**Dependencies:**
- PostgreSQL: User profiles, stocks, reports
- Redis: Cache for frequently accessed portfolios
- Auth Service: JWT validation (via shared secret or public key)

**Configuration:**
```typescript
{
  DATABASE_URL: string,
  REDIS_URL: string,
  JWT_SECRET: string,
  MAX_STOCKS_PER_USER: number,  // e.g., 200
  DEFAULT_LLM_QUOTA: number     // e.g., 1000
}
```

### 3. Analysis Service (Python + FastAPI)

**Responsibilities:**
- Coordinate analysis task creation
- Aggregate analysis results
- Provide query interface for stock data
- Manage task scheduling

**Key Endpoints:**
```
POST   /analysis/trigger       - Manually trigger analysis
GET    /analysis/stock/:symbol - Get latest data for symbol
GET    /analysis/user/:userId  - Get user's analysis results
GET    /analysis/tasks/status  - Get task queue status
POST   /analysis/schedule      - Configure scheduled tasks
GET    /analysis/health        - Health check endpoint
```

**Dependencies:**
- PostgreSQL: Articles, sentiment, aggregates
- RabbitMQ: Task queue for workers
- Redis: Result caching
- ChromaDB: Vector search queries

**Configuration:**
```python
{
    "DATABASE_URL": str,
    "RABBITMQ_URL": str,
    "REDIS_URL": str,
    "CHROMA_HOST": str,
    "SCHEDULE_CRON": str,        # e.g., "0 6 * * *"
    "FETCH_TIMEOUT": int,        # seconds
    "MAX_RETRIES": int
}
```

### 4. Worker Service (Python + Celery)

**Responsibilities:**
- Execute background tasks asynchronously
- Fetch news from external APIs
- Generate article embeddings
- Perform sentiment analysis
- Generate user reports

**Task Types:**
```python
@celery_app.task
def fetch_news_task(symbol: str, since: datetime) -> dict
    """Fetch news articles for a stock symbol"""

@celery_app.task
def embed_article_task(article_id: str) -> dict
    """Generate embedding for an article"""

@celery_app.task
def analyze_sentiment_task(article_id: str) -> dict
    """Analyze sentiment of an article"""

@celery_app.task
def generate_user_report_task(user_id: str, date: str) -> dict
    """Generate daily report for a user"""

@celery_app.task
def aggregate_daily_data_task(symbol: str, date: str) -> dict
    """Aggregate daily data for a symbol"""
```

**Dependencies:**
- RabbitMQ: Task broker
- Redis: Result backend
- PostgreSQL: Data persistence
- ChromaDB: Vector storage
- External APIs: News sources (NewsAPI, Alpha Vantage, etc.)
- OpenAI/Anthropic: LLM for advanced analysis

**Configuration:**
```python
{
    "CELERY_BROKER_URL": str,
    "CELERY_RESULT_BACKEND": str,
    "DATABASE_URL": str,
    "CHROMA_HOST": str,
    "NEWS_API_KEY": str,
    "OPENAI_API_KEY": str,
    "EMBEDDING_MODEL": str,      # e.g., "text-embedding-3-large"
    "WORKER_CONCURRENCY": int,   # e.g., 4
    "TASK_TIME_LIMIT": int       # seconds
}
```

## Data Models

### Database Schema (PostgreSQL)

```sql
-- Users and Authentication
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(20) DEFAULT 'user',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    token_hash TEXT NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    revoked BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- User Profiles and Portfolios
CREATE TABLE user_profiles (
    user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    stock_limit INTEGER DEFAULT 200,
    llm_quota INTEGER DEFAULT 1000,
    llm_used INTEGER DEFAULT 0,
    timezone VARCHAR(100) DEFAULT 'UTC',
    preferences JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE user_stocks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    symbol VARCHAR(20) NOT NULL,
    added_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, symbol)
);

CREATE INDEX idx_user_stocks_user_id ON user_stocks(user_id);
CREATE INDEX idx_user_stocks_symbol ON user_stocks(symbol);

-- Stock Data
CREATE TABLE tickers (
    symbol VARCHAR(20) PRIMARY KEY,
    name VARCHAR(255),
    exchange VARCHAR(50),
    sector VARCHAR(100),
    industry VARCHAR(100),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- News Articles
CREATE TABLE articles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    symbol VARCHAR(20) REFERENCES tickers(symbol),
    title TEXT NOT NULL,
    url TEXT NOT NULL,
    source VARCHAR(255),
    author VARCHAR(255),
    published_at TIMESTAMPTZ,
    content TEXT,
    content_hash VARCHAR(64),
    raw_data JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(content_hash)
);

CREATE INDEX idx_articles_symbol ON articles(symbol);
CREATE INDEX idx_articles_published ON articles(published_at DESC);
CREATE INDEX idx_articles_content_hash ON articles(content_hash);

-- Embeddings
CREATE TABLE article_embeddings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    article_id UUID REFERENCES articles(id) ON DELETE CASCADE,
    vector_id TEXT NOT NULL,
    model VARCHAR(100),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(article_id, model)
);

CREATE INDEX idx_embeddings_article ON article_embeddings(article_id);

-- Sentiment Analysis
CREATE TABLE article_sentiments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    article_id UUID REFERENCES articles(id) ON DELETE CASCADE,
    model VARCHAR(50),
    sentiment_score NUMERIC(5,2),
    confidence NUMERIC(5,2),
    keywords TEXT[],
    summary TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(article_id, model)
);

CREATE INDEX idx_sentiments_article ON article_sentiments(article_id);

-- Daily Aggregates
CREATE TABLE daily_aggregates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    symbol VARCHAR(20) REFERENCES tickers(symbol),
    date DATE NOT NULL,
    article_count INTEGER,
    sentiment_avg NUMERIC(5,2),
    sentiment_std NUMERIC(5,2),
    keywords TEXT[],
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(symbol, date)
);

CREATE INDEX idx_daily_aggregates_symbol_date ON daily_aggregates(symbol, date DESC);

-- User Reports
CREATE TABLE user_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    report_date DATE NOT NULL,
    summary_text TEXT,
    summary_json JSONB,
    storage_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, report_date)
);

CREATE INDEX idx_user_reports_user_date ON user_reports(user_id, report_date DESC);

-- Task Tracking
CREATE TABLE task_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id VARCHAR(255) UNIQUE,
    task_name VARCHAR(100),
    task_args JSONB,
    status VARCHAR(20),
    result JSONB,
    error TEXT,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_task_logs_status ON task_logs(status);
CREATE INDEX idx_task_logs_created ON task_logs(created_at DESC);
```

### Vector Database Schema (ChromaDB)

```python
# Collection per user for personalized embeddings
collection_name = f"user_{user_id}_articles"

# Metadata structure
{
    "article_id": str,
    "symbol": str,
    "published_at": str,
    "source": str,
    "sentiment_score": float
}
```

### Cache Schema (Redis)

```
# User session
session:{user_id} -> {user_data_json}  [TTL: 1 hour]

# User portfolio cache
portfolio:{user_id} -> {stocks_json}  [TTL: 5 minutes]

# Analysis results cache
analysis:{symbol}:{date} -> {results_json}  [TTL: 1 hour]

# Rate limiting
ratelimit:{user_id}:{endpoint} -> count  [TTL: 1 minute]

# Token blacklist
blacklist:{token_hash} -> 1  [TTL: token_expiry]
```

## Error Handling

### Error Response Format

All services return errors in consistent format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {},
    "trace_id": "uuid"
  }
}
```

### Error Codes

```
AUTH_001: Invalid credentials
AUTH_002: Token expired
AUTH_003: Token invalid
USER_001: User not found
USER_002: Quota exceeded
USER_003: Invalid stock symbol
ANALYSIS_001: Task failed
ANALYSIS_002: Data not available
WORKER_001: Fetch timeout
WORKER_002: External API error
SYSTEM_001: Database error
SYSTEM_002: Service unavailable
```

### Retry Strategy

```python
# Exponential backoff for failed tasks
retry_delays = [60, 300, 900]  # 1min, 5min, 15min

# Circuit breaker for external APIs
max_failures = 5
reset_timeout = 300  # 5 minutes
```

## Testing Strategy

### Unit Tests

**Coverage Target: 80%**

- Auth Service: JWT generation, password hashing, validation logic
- User Service: Portfolio management, quota enforcement
- Analysis Service: Data aggregation, query logic
- Worker Service: Task execution, data processing

**Tools:**
- Jest (Node.js services)
- pytest (Python services)
- Mock external dependencies (APIs, databases)

### Integration Tests

**Coverage Target: Key workflows**

- User registration → Login → Add stocks → Trigger analysis
- Scheduled task → Worker execution → Report generation
- API Gateway → Service routing → Response validation

**Tools:**
- Supertest (API testing)
- Docker Compose (test environment)
- Test databases (PostgreSQL, Redis)

### End-to-End Tests

**Coverage Target: Critical user journeys**

- Complete user onboarding flow
- Daily analysis workflow
- Report retrieval and display

**Tools:**
- Playwright or Cypress (frontend)
- Postman/Newman (API workflows)

### Performance Tests

**Targets:**
- API response time: < 200ms (p95)
- Task processing: 100 tasks/minute per worker
- Database queries: < 100ms (p95)
- Concurrent users: 1000+

**Tools:**
- k6 or Artillery (load testing)
- Prometheus + Grafana (monitoring)

## Deployment Strategy

### Local Development (Docker Compose)

```yaml
services:
  - postgres (persistent volume)
  - redis
  - rabbitmq (with management UI)
  - chroma
  - auth-service
  - user-service
  - analysis-service
  - worker (scalable replicas)
  - traefik (API gateway)
```

### Production (Kubernetes)

```
Namespaces:
  - stock-platform-prod
  - stock-platform-staging

Deployments:
  - auth-service (2+ replicas, HPA)
  - user-service (2+ replicas, HPA)
  - analysis-service (2+ replicas, HPA)
  - worker (KEDA autoscaling based on queue length)

StatefulSets:
  - postgres (with PVC)
  - rabbitmq (with PVC)
  - chroma (with PVC)

Services:
  - LoadBalancer for API Gateway
  - ClusterIP for internal services

ConfigMaps & Secrets:
  - Database credentials
  - API keys
  - JWT secrets
```

### CI/CD Pipeline

```
1. Code Push → GitHub
2. Run Tests (unit, integration)
3. Build Docker Images
4. Push to Container Registry
5. Deploy to Staging
6. Run E2E Tests
7. Manual Approval
8. Deploy to Production
9. Health Check Verification
```

## Security Considerations

1. **Authentication & Authorization**
   - JWT with short expiry (15 minutes)
   - Refresh tokens with rotation
   - Role-based access control (RBAC)

2. **Data Protection**
   - Passwords hashed with bcrypt (10+ rounds)
   - Database encryption at rest
   - TLS for all external communication

3. **API Security**
   - Rate limiting per user/IP
   - Input validation and sanitization
   - CORS configuration
   - API key rotation for external services

4. **Infrastructure Security**
   - Network policies (Kubernetes)
   - Secret management (Vault or cloud provider)
   - Regular security updates
   - Audit logging

## Monitoring and Observability

### Metrics (Prometheus)

```
- HTTP request rate, latency, errors (per service)
- Task queue length, processing rate
- Database connection pool usage
- Cache hit/miss ratio
- Worker utilization
- LLM API usage and costs
```

### Logging (Structured JSON)

```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "level": "info",
  "service": "analysis-service",
  "trace_id": "uuid",
  "user_id": "uuid",
  "message": "Task completed",
  "duration_ms": 1234
}
```

### Tracing (OpenTelemetry)

- Distributed tracing across services
- Request flow visualization
- Performance bottleneck identification

### Alerting

```
Critical:
  - Service down > 1 minute
  - Database connection failure
  - Queue length > 10000

Warning:
  - API latency > 1s (p95)
  - Error rate > 5%
  - Disk usage > 80%
```

## Scalability Considerations

### Horizontal Scaling

- Stateless services: Scale by adding replicas
- Workers: Scale based on queue length (KEDA)
- Database: Read replicas for query load

### Vertical Scaling

- Increase worker resources for CPU-intensive tasks
- Larger database instances for storage growth

### Data Partitioning

- Partition articles by date (monthly tables)
- Shard vector database by user cohorts
- Archive old data to cold storage (S3/HDD)

### Caching Strategy

- Cache user portfolios (5 min TTL)
- Cache analysis results (1 hour TTL)
- Cache stock metadata (24 hour TTL)
- Invalidate on updates

## Future Enhancements

1. **Real-time Updates**
   - WebSocket support for live analysis updates
   - Server-Sent Events for progress tracking

2. **Advanced Analytics**
   - Custom ML models for sentiment
   - Predictive analytics
   - Correlation analysis

3. **Multi-Region Deployment**
   - Geographic distribution
   - Data residency compliance

4. **Mobile Applications**
   - Native iOS/Android apps
   - Push notifications

5. **API Marketplace**
   - Public API for third-party integrations
   - Webhook support
