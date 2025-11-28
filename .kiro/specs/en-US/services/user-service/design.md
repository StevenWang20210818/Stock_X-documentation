# Design Document - User Service

## Overview

The User Service is a Node.js microservice built with Fastify, managing user profiles, stock portfolios, and usage quotas. It provides a RESTful API for CRUD operations on user-specific data, implements caching for performance optimization, and enforces business rules such as stock limits and quota management. The service integrates with Auth Service for authentication and maintains data isolation between users.

## Architecture

### Technology Stack

- **Runtime**: Node.js 20 LTS
- **Framework**: Express 4.x
- **Language**: TypeScript 5.x
- **Database**: PostgreSQL 15 (via pg library)
- **Cache**: Redis 7 (via ioredis library)
- **Validation**: express-validator
- **Testing**: Jest, Supertest
- **Logging**: Winston or Morgan

### Service Structure

```
user-service/
├── src/
│   ├── index.ts                 # Application entry point
│   ├── app.ts                   # Express app configuration
│   ├── config/
│   │   └── index.ts
│   ├── routes/
│   │   ├── user.routes.ts
│   │   ├── portfolio.routes.ts
│   │   ├── reports.routes.ts
│   │   └── health.routes.ts
│   ├── controllers/
│   │   ├── user.controller.ts
│   │   ├── portfolio.controller.ts
│   │   └── reports.controller.ts
│   ├── services/
│   │   ├── user.service.ts
│   │   ├── portfolio.service.ts
│   │   ├── quota.service.ts
│   │   └── cache.service.ts
│   ├── repositories/
│   │   ├── user.repository.ts
│   │   ├── portfolio.repository.ts
│   │   └── reports.repository.ts
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   └── validation.middleware.ts
│   ├── models/
│   │   ├── user.model.ts
│   │   ├── portfolio.model.ts
│   │   └── report.model.ts
│   ├── utils/
│   │   ├── errors.ts
│   │   ├── logger.ts
│   │   └── validators.ts
│   └── db/
│       ├── connection.ts
│       └── migrations/
├── tests/
├── Dockerfile
├── package.json
└── tsconfig.json
```

## Components and Interfaces

### API Endpoints

#### GET /user/profile
```typescript
Headers: Authorization: Bearer <token>

Response (200):
{
  userId: string,
  email: string,
  stockLimit: number,
  currentStockCount: number,
  llmQuota: number,
  llmUsed: number,
  timezone: string,
  preferences: object,
  createdAt: string,
  updatedAt: string
}
```

#### PATCH /user/profile
```typescript
Headers: Authorization: Bearer <token>

Request:
{
  timezone?: string,
  preferences?: object
}

Response (200):
{
  userId: string,
  timezone: string,
  preferences: object,
  updatedAt: string
}
```

#### GET /user/stocks
```typescript
Headers: Authorization: Bearer <token>

Response (200):
{
  stocks: [
    {
      symbol: string,
      addedAt: string
    }
  ],
  total: number,
  limit: number
}
```

#### POST /user/stocks
```typescript
Headers: Authorization: Bearer <token>

Request:
{
  symbols: string[]  // Single or multiple
}

Response (201):
{
  added: string[],
  failed: [
    {
      symbol: string,
      reason: string
    }
  ],
  total: number
}
```

#### DELETE /user/stocks/:symbol
```typescript
Headers: Authorization: Bearer <token>

Response (200):
{
  message: string,
  symbol: string,
  remainingCount: number
}
```

#### GET /user/reports
```typescript
Headers: Authorization: Bearer <token>

Query Parameters:
- from?: string (ISO date)
- to?: string (ISO date)
- limit?: number (default: 30)

Response (200):
{
  reports: [
    {
      id: string,
      reportDate: string,
      stockCount: number,
      summaryUrl: string,
      createdAt: string
    }
  ],
  total: number
}
```

#### GET /user/reports/:date
```typescript
Headers: Authorization: Bearer <token>

Response (200):
{
  id: string,
  userId: string,
  reportDate: string,
  stockCount: number,
  summaryText: string,
  summaryJson: object,
  storageUrl: string,
  createdAt: string
}
```

## Data Models

### Database Schema

```sql
-- User profiles (extends users table from auth service)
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

-- User stock portfolios
CREATE TABLE user_stocks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    symbol VARCHAR(20) NOT NULL,
    added_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, symbol)
);

CREATE INDEX idx_user_stocks_user_id ON user_stocks(user_id);
CREATE INDEX idx_user_stocks_symbol ON user_stocks(symbol);

-- User reports metadata
CREATE TABLE user_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    report_date DATE NOT NULL,
    stock_count INTEGER,
    summary_text TEXT,
    summary_json JSONB,
    storage_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, report_date)
);

CREATE INDEX idx_user_reports_user_date ON user_reports(user_id, report_date DESC);
```

### TypeScript Models

```typescript
interface UserProfile {
  userId: string;
  stockLimit: number;
  currentStockCount: number;
  llmQuota: number;
  llmUsed: number;
  timezone: string;
  preferences: Record<string, any>;
  createdAt: Date;
  updatedAt: Date;
}

interface UserStock {
  id: string;
  userId: string;
  symbol: string;
  addedAt: Date;
}

interface UserReport {
  id: string;
  userId: string;
  reportDate: string;
  stockCount: number;
  summaryText?: string;
  summaryJson?: Record<string, any>;
  storageUrl?: string;
  createdAt: Date;
}

interface StockAddResult {
  added: string[];
  failed: Array<{
    symbol: string;
    reason: string;
  }>;
  total: number;
}
```

### Redis Cache Schema

```
# User profile cache
profile:{userId} -> UserProfile JSON [TTL: 5 minutes]

# User portfolio cache
portfolio:{userId} -> UserStock[] JSON [TTL: 5 minutes]

# Quota cache
quota:{userId}:llm -> number [TTL: until daily reset]

# Stock count cache
stockcount:{userId} -> number [TTL: 5 minutes]
```

## Core Services

### UserService

```typescript
class UserService {
  async getProfile(userId: string): Promise<UserProfile>
  async updateProfile(userId: string, updates: Partial<UserProfile>): Promise<UserProfile>
  async getQuotaUsage(userId: string): Promise<QuotaUsage>
  async incrementQuota(userId: string, quotaType: string, amount: number): Promise<void>
  async resetDailyQuotas(): Promise<void>
}
```

### PortfolioService

```typescript
class PortfolioService {
  async getStocks(userId: string): Promise<UserStock[]>
  async addStocks(userId: string, symbols: string[]): Promise<StockAddResult>
  async removeStock(userId: string, symbol: string): Promise<void>
  async getStockCount(userId: string): Promise<number>
  async validateStockLimit(userId: string, additionalCount: number): Promise<boolean>
}
```

### QuotaService

```typescript
class QuotaService {
  async checkQuota(userId: string, quotaType: string): Promise<boolean>
  async incrementUsage(userId: string, quotaType: string, amount: number): Promise<void>
  async getUsage(userId: string, quotaType: string): Promise<number>
  async resetQuota(userId: string, quotaType: string): Promise<void>
  async resetAllQuotas(): Promise<void>
}
```

### CacheService

```typescript
class CacheService {
  async get<T>(key: string): Promise<T | null>
  async set(key: string, value: any, ttl?: number): Promise<void>
  async del(key: string): Promise<void>
  async invalidateUserCache(userId: string): Promise<void>
}
```

## Business Logic

### Stock Addition Flow

```typescript
async addStocks(userId: string, symbols: string[]): Promise<StockAddResult> {
  // 1. Validate symbols format
  const validSymbols = symbols.filter(s => /^[A-Z]{1,5}$/.test(s));
  const invalidSymbols = symbols.filter(s => !/^[A-Z]{1,5}$/.test(s));
  
  // 2. Check stock limit
  const currentCount = await this.getStockCount(userId);
  const profile = await this.userService.getProfile(userId);
  
  if (currentCount + validSymbols.length > profile.stockLimit) {
    throw new QuotaExceededError('Stock limit exceeded');
  }
  
  // 3. Filter out duplicates
  const existing = await this.repository.getStocksByUser(userId);
  const existingSymbols = new Set(existing.map(s => s.symbol));
  const newSymbols = validSymbols.filter(s => !existingSymbols.has(s));
  
  // 4. Add stocks to database
  const added = await this.repository.addStocks(userId, newSymbols);
  
  // 5. Invalidate cache
  await this.cache.invalidateUserCache(userId);
  
  // 6. Return result
  return {
    added: added.map(s => s.symbol),
    failed: invalidSymbols.map(s => ({
      symbol: s,
      reason: 'Invalid format'
    })),
    total: currentCount + added.length
  };
}
```

### Quota Management Flow

```typescript
async incrementQuota(userId: string, quotaType: string, amount: number): Promise<void> {
  // 1. Check if user is admin (bypass quota)
  const profile = await this.getProfile(userId);
  if (profile.role === 'admin') {
    return;
  }
  
  // 2. Get current usage from cache or database
  const cacheKey = `quota:${userId}:${quotaType}`;
  let usage = await this.cache.get<number>(cacheKey);
  
  if (usage === null) {
    usage = await this.repository.getQuotaUsage(userId, quotaType);
  }
  
  // 3. Check if quota would be exceeded
  const quota = profile[`${quotaType}Quota`];
  if (usage + amount > quota) {
    throw new QuotaExceededError(`${quotaType} quota exceeded`);
  }
  
  // 4. Increment usage
  const newUsage = usage + amount;
  await this.repository.updateQuotaUsage(userId, quotaType, newUsage);
  await this.cache.set(cacheKey, newUsage, 86400); // 24 hours
}
```

## Error Handling

### Error Codes

```typescript
enum UserErrorCode {
  USER_NOT_FOUND = 'USER_001',
  STOCK_LIMIT_EXCEEDED = 'USER_002',
  INVALID_STOCK_SYMBOL = 'USER_003',
  STOCK_NOT_FOUND = 'USER_004',
  QUOTA_EXCEEDED = 'USER_005',
  INVALID_TIMEZONE = 'USER_006',
  REPORT_NOT_FOUND = 'USER_007',
  VALIDATION_ERROR = 'USER_008',
  INTERNAL_ERROR = 'USER_999'
}
```

## Performance Optimization

### Caching Strategy

```typescript
// Cache user profile for 5 minutes
async getProfile(userId: string): Promise<UserProfile> {
  const cacheKey = `profile:${userId}`;
  const cached = await this.cache.get<UserProfile>(cacheKey);
  
  if (cached) {
    return cached;
  }
  
  const profile = await this.repository.getProfile(userId);
  await this.cache.set(cacheKey, profile, 300); // 5 minutes
  
  return profile;
}

// Invalidate cache on updates
async updateProfile(userId: string, updates: Partial<UserProfile>): Promise<UserProfile> {
  const profile = await this.repository.updateProfile(userId, updates);
  await this.cache.del(`profile:${userId}`);
  await this.cache.del(`portfolio:${userId}`);
  return profile;
}
```

### Database Query Optimization

```sql
-- Use indexes for common queries
CREATE INDEX idx_user_stocks_user_id ON user_stocks(user_id);
CREATE INDEX idx_user_reports_user_date ON user_reports(user_id, report_date DESC);

-- Optimize stock count query
SELECT COUNT(*) FROM user_stocks WHERE user_id = $1;

-- Optimize portfolio retrieval with limit
SELECT symbol, added_at 
FROM user_stocks 
WHERE user_id = $1 
ORDER BY added_at DESC 
LIMIT 200;
```

## Testing Strategy

### Unit Tests

```typescript
describe('PortfolioService', () => {
  describe('addStocks', () => {
    it('should add valid stocks');
    it('should reject invalid symbols');
    it('should enforce stock limit');
    it('should filter duplicates');
    it('should invalidate cache');
  });
  
  describe('removeStock', () => {
    it('should remove existing stock');
    it('should throw error for non-existent stock');
    it('should invalidate cache');
  });
});

describe('QuotaService', () => {
  it('should check quota availability');
  it('should increment usage');
  it('should throw error when quota exceeded');
  it('should bypass quota for admin users');
  it('should reset daily quotas');
});
```

### Integration Tests

```typescript
describe('User API', () => {
  describe('GET /user/profile', () => {
    it('should return user profile');
    it('should return 401 without auth');
  });
  
  describe('POST /user/stocks', () => {
    it('should add stocks to portfolio');
    it('should return 400 for invalid symbols');
    it('should return 403 when limit exceeded');
  });
  
  describe('GET /user/reports', () => {
    it('should return report history');
    it('should filter by date range');
    it('should paginate results');
  });
});
```

## Deployment Configuration

### Environment Variables

```bash
PORT=8002
NODE_ENV=production
DATABASE_URL=postgresql://user:pass@postgres:5432/stockdb
REDIS_URL=redis://redis:6379
JWT_SECRET=shared-secret-with-auth-service
DEFAULT_STOCK_LIMIT=200
DEFAULT_LLM_QUOTA=1000
LOG_LEVEL=info
```

### Health Checks

```typescript
// Express health check routes
app.get('/health', async (req, res) => {
  const dbHealthy = await checkDatabaseConnection();
  const redisHealthy = await checkRedisConnection();
  
  res.status(200).json({
    status: dbHealthy && redisHealthy ? 'healthy' : 'degraded',
    timestamp: new Date().toISOString(),
    dependencies: {
      database: dbHealthy ? 'healthy' : 'unhealthy',
      redis: redisHealthy ? 'healthy' : 'unhealthy'
    }
  });
});
```

## Monitoring

### Metrics

```
- user_profile_requests_total
- user_stocks_added_total
- user_stocks_removed_total
- user_quota_exceeded_total{type}
- user_cache_hit_ratio
- user_request_duration_seconds
```

### Logging

```typescript
// Structured logging with Winston
logger.info('User added stocks', {
  userId: 'uuid',
  action: 'add_stocks',
  symbols: ['AAPL', 'TSLA'],
  result: 'success',
  timestamp: new Date().toISOString()
});
```
