# Design Document - Auth Service

## Overview

The Auth Service is a Node.js microservice built with Express framework, providing authentication and authorization capabilities for the Stock Analysis Platform. It implements JWT-based authentication with refresh token rotation, secure password management using bcrypt, and rate limiting to prevent abuse. The service is designed to be stateless for horizontal scalability while maintaining session state through database-backed refresh tokens.

## Architecture

### Technology Stack

- **Runtime**: Node.js 20 LTS
- **Framework**: Express 4.x (familiar and widely used)
- **Language**: TypeScript 5.x
- **Database**: PostgreSQL 15 (via pg library)
- **Cache**: Redis 7 (via ioredis library)
- **Authentication**: jsonwebtoken, bcrypt
- **Validation**: express-validator
- **Testing**: Jest, Supertest
- **Logging**: Winston or Morgan

### Service Structure

```
auth-service/
├── src/
│   ├── index.ts                 # Application entry point
│   ├── app.ts                   # Express app configuration
│   ├── config/
│   │   └── index.ts             # Configuration management
│   ├── routes/
│   │   ├── auth.routes.ts       # Auth endpoints
│   │   └── health.routes.ts     # Health check endpoints
│   ├── controllers/
│   │   └── auth.controller.ts   # Request handlers
│   ├── services/
│   │   ├── auth.service.ts      # Business logic
│   │   ├── token.service.ts     # JWT operations
│   │   └── password.service.ts  # Password hashing
│   ├── repositories/
│   │   ├── user.repository.ts   # User data access
│   │   └── token.repository.ts  # Token data access
│   ├── middleware/
│   │   ├── auth.middleware.ts   # JWT validation
│   │   └── ratelimit.middleware.ts # Rate limiting
│   ├── models/
│   │   ├── user.model.ts        # User type definitions
│   │   └── token.model.ts       # Token type definitions
│   ├── utils/
│   │   ├── errors.ts            # Custom error classes
│   │   ├── logger.ts            # Logger configuration
│   │   └── validation.ts        # Input validators
│   └── db/
│       ├── connection.ts        # Database connection pool
│       └── migrations/          # SQL migration files
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── Dockerfile
├── package.json
├── tsconfig.json
└── .env.example
```

## Components and Interfaces

### 1. API Endpoints

#### POST /auth/register
```typescript
Request:
{
  email: string,      // Valid email format
  password: string    // Min 8 chars, 1 letter, 1 number
}

Response (201):
{
  user: {
    id: string,
    email: string,
    role: string,
    createdAt: string
  }
}

Errors:
- 400: Validation error
- 409: Email already exists
- 500: Internal server error
```

#### POST /auth/login
```typescript
Request:
{
  email: string,
  password: string
}

Response (200):
{
  accessToken: string,
  refreshToken: string,
  tokenType: "Bearer",
  expiresIn: number,
  user: {
    id: string,
    email: string,
    role: string
  }
}

Errors:
- 400: Validation error
- 401: Invalid credentials
- 429: Too many attempts
- 500: Internal server error
```

#### POST /auth/refresh
```typescript
Request:
{
  refreshToken: string
}

Response (200):
{
  accessToken: string,
  refreshToken: string,
  tokenType: "Bearer",
  expiresIn: number
}

Errors:
- 400: Validation error
- 401: Invalid or expired token
- 500: Internal server error
```

#### POST /auth/logout
```typescript
Request:
{
  refreshToken: string
}

Response (204):
No content

Errors:
- 500: Internal server error
```

#### GET /auth/me
```typescript
Headers:
Authorization: Bearer <access_token>

Response (200):
{
  user: {
    id: string,
    email: string,
    role: string,
    createdAt: string
  }
}

Errors:
- 401: Unauthorized
- 500: Internal server error
```

#### GET /health
```typescript
Response (200):
{
  status: "healthy" | "degraded" | "unhealthy",
  timestamp: string,
  uptime: number,
  dependencies: {
    database: "healthy" | "unhealthy",
    redis: "healthy" | "unhealthy"
  }
}
```

### 2. Core Services

#### AuthService
```typescript
class AuthService {
  async register(email: string, password: string): Promise<User>
  async login(email: string, password: string): Promise<AuthTokens>
  async refreshTokens(refreshToken: string): Promise<AuthTokens>
  async logout(refreshToken: string): Promise<void>
  async getCurrentUser(userId: string): Promise<User>
}
```

#### TokenService
```typescript
class TokenService {
  generateAccessToken(payload: TokenPayload): string
  generateRefreshToken(payload: TokenPayload): string
  verifyAccessToken(token: string): TokenPayload
  verifyRefreshToken(token: string): TokenPayload
  hashToken(token: string): string
}
```

#### PasswordService
```typescript
class PasswordService {
  async hash(password: string): Promise<string>
  async compare(password: string, hash: string): Promise<boolean>
  validateStrength(password: string): boolean
}
```

### 3. Data Models

#### User Model
```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  role: 'user' | 'admin';
  createdAt: Date;
  updatedAt: Date;
}

interface UserDTO {
  id: string;
  email: string;
  role: string;
  createdAt: string;
}
```

#### Token Model
```typescript
interface RefreshToken {
  id: string;
  userId: string;
  tokenHash: string;
  expiresAt: Date;
  revoked: boolean;
  createdAt: Date;
}

interface TokenPayload {
  userId: string;
  email: string;
  role: string;
  iat?: number;
  exp?: number;
}

interface AuthTokens {
  accessToken: string;
  refreshToken: string;
  tokenType: 'Bearer';
  expiresIn: number;
}
```

### 4. Database Schema

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(20) DEFAULT 'user' CHECK (role IN ('user', 'admin')),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);

-- Refresh tokens table
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash TEXT NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    revoked BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_token_hash ON refresh_tokens(token_hash);
CREATE INDEX idx_refresh_tokens_expires_at ON refresh_tokens(expires_at);
```

### 5. Redis Schema

```
# Rate limiting
ratelimit:login:{email} -> count [TTL: 900s]
ratelimit:login:{ip} -> count [TTL: 900s]

# Token blacklist
blacklist:{token_hash} -> 1 [TTL: token_expiry]

# Failed login attempts
failed_attempts:{email} -> count [TTL: 900s]
```

## Security Implementation

### Password Hashing

```typescript
// Using bcrypt with 10 rounds (configurable)
const BCRYPT_ROUNDS = parseInt(process.env.BCRYPT_ROUNDS || '10');

async function hashPassword(password: string): Promise<string> {
  return bcrypt.hash(password, BCRYPT_ROUNDS);
}

async function comparePassword(password: string, hash: string): Promise<boolean> {
  return bcrypt.compare(password, hash);
}
```

### JWT Configuration

```typescript
const JWT_CONFIG = {
  accessToken: {
    secret: process.env.JWT_SECRET!,
    expiresIn: '15m'
  },
  refreshToken: {
    secret: process.env.JWT_REFRESH_SECRET!,
    expiresIn: '7d'
  }
};

// Access token payload
{
  userId: string,
  email: string,
  role: string,
  type: 'access',
  iat: number,
  exp: number
}

// Refresh token payload
{
  userId: string,
  type: 'refresh',
  iat: number,
  exp: number
}
```

### Rate Limiting Strategy

```typescript
const RATE_LIMITS = {
  login: {
    maxAttempts: 5,
    windowMs: 15 * 60 * 1000, // 15 minutes
    blockDurationMs: 15 * 60 * 1000
  },
  register: {
    maxAttempts: 3,
    windowMs: 60 * 60 * 1000, // 1 hour
    blockDurationMs: 60 * 60 * 1000
  }
};

async function checkRateLimit(key: string, limit: RateLimit): Promise<boolean> {
  const count = await redis.incr(key);
  if (count === 1) {
    await redis.expire(key, limit.windowMs / 1000);
  }
  return count <= limit.maxAttempts;
}
```

### Token Rotation Flow

```
1. User logs in
   → Generate access token (15m) + refresh token (7d)
   → Store refresh token hash in database
   → Return both tokens

2. Access token expires
   → Client sends refresh token
   → Verify refresh token signature and expiry
   → Check if token is revoked in database
   → Generate new access token + new refresh token
   → Revoke old refresh token
   → Store new refresh token hash
   → Return new tokens

3. User logs out
   → Mark refresh token as revoked in database
   → Add token hash to Redis blacklist
   → Return success
```

## Error Handling

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
    traceId: string;
  };
}
```

### Error Codes

```typescript
enum AuthErrorCode {
  INVALID_CREDENTIALS = 'AUTH_001',
  TOKEN_EXPIRED = 'AUTH_002',
  TOKEN_INVALID = 'AUTH_003',
  EMAIL_EXISTS = 'AUTH_004',
  VALIDATION_ERROR = 'AUTH_005',
  RATE_LIMIT_EXCEEDED = 'AUTH_006',
  INTERNAL_ERROR = 'AUTH_999'
}
```

### Error Handling Middleware

```typescript
app.use((error: Error, req: Request, res: Response, next: NextFunction) => {
  const traceId = req.id;
  
  // Log error
  logger.error({
    err: error,
    traceId,
    url: req.url,
    method: req.method
  });

  // Map error to response
  if (error instanceof ValidationError) {
    return res.status(400).json({
      error: {
        code: AuthErrorCode.VALIDATION_ERROR,
        message: error.message,
        details: error.details,
        traceId
      }
    });
  }

  // Default error response
  return res.status(500).json({
    error: {
      code: AuthErrorCode.INTERNAL_ERROR,
      message: 'Internal server error',
      traceId
    }
  });
});
```

## Configuration Management

```typescript
// config/index.ts
interface Config {
  server: {
    port: number;
    host: string;
    env: 'development' | 'production' | 'test';
  };
  database: {
    url: string;
    poolMin: number;
    poolMax: number;
  };
  redis: {
    url: string;
    maxRetriesPerRequest: number;
  };
  jwt: {
    secret: string;
    refreshSecret: string;
    accessExpiry: string;
    refreshExpiry: string;
  };
  bcrypt: {
    rounds: number;
  };
  rateLimit: {
    enabled: boolean;
    maxAttempts: number;
    windowMs: number;
  };
}

export const config: Config = {
  server: {
    port: parseInt(process.env.PORT || '8001'),
    host: process.env.HOST || '0.0.0.0',
    env: (process.env.NODE_ENV as any) || 'development'
  },
  database: {
    url: process.env.DATABASE_URL!,
    poolMin: 2,
    poolMax: 10
  },
  redis: {
    url: process.env.REDIS_URL!,
    maxRetriesPerRequest: 3
  },
  jwt: {
    secret: process.env.JWT_SECRET!,
    refreshSecret: process.env.JWT_REFRESH_SECRET!,
    accessExpiry: '15m',
    refreshExpiry: '7d'
  },
  bcrypt: {
    rounds: parseInt(process.env.BCRYPT_ROUNDS || '10')
  },
  rateLimit: {
    enabled: process.env.RATE_LIMIT_ENABLED !== 'false',
    maxAttempts: 5,
    windowMs: 15 * 60 * 1000
  }
};
```

## Testing Strategy

### Unit Tests

```typescript
describe('AuthService', () => {
  describe('register', () => {
    it('should create user with hashed password');
    it('should throw error if email exists');
    it('should validate email format');
    it('should validate password strength');
  });

  describe('login', () => {
    it('should return tokens for valid credentials');
    it('should throw error for invalid email');
    it('should throw error for invalid password');
    it('should increment failed attempts counter');
  });

  describe('refreshTokens', () => {
    it('should issue new tokens for valid refresh token');
    it('should revoke old refresh token');
    it('should throw error for expired token');
    it('should throw error for revoked token');
  });
});

describe('TokenService', () => {
  it('should generate valid access token');
  it('should generate valid refresh token');
  it('should verify token signature');
  it('should detect expired tokens');
  it('should hash tokens consistently');
});

describe('PasswordService', () => {
  it('should hash password with bcrypt');
  it('should compare passwords correctly');
  it('should validate password strength');
  it('should reject weak passwords');
});
```

### Integration Tests

```typescript
describe('Auth API', () => {
  describe('POST /auth/register', () => {
    it('should register new user');
    it('should return 409 for existing email');
    it('should return 400 for invalid input');
  });

  describe('POST /auth/login', () => {
    it('should login with valid credentials');
    it('should return 401 for invalid credentials');
    it('should return 429 after rate limit exceeded');
  });

  describe('POST /auth/refresh', () => {
    it('should refresh tokens');
    it('should revoke old refresh token');
    it('should return 401 for invalid token');
  });

  describe('POST /auth/logout', () => {
    it('should revoke refresh token');
    it('should add token to blacklist');
  });

  describe('GET /auth/me', () => {
    it('should return user profile with valid token');
    it('should return 401 without token');
    it('should return 401 with expired token');
  });
});
```

## Deployment Configuration

### Environment Variables

```bash
# Server
PORT=8001
HOST=0.0.0.0
NODE_ENV=production

# Database
DATABASE_URL=postgresql://user:pass@postgres:5432/stockdb

# Redis
REDIS_URL=redis://redis:6379

# JWT
JWT_SECRET=your-secret-key-change-in-production
JWT_REFRESH_SECRET=your-refresh-secret-key-change-in-production

# Security
BCRYPT_ROUNDS=10
RATE_LIMIT_ENABLED=true

# Logging
LOG_LEVEL=info
```

### Dockerfile

```dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine

WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

EXPOSE 8001
CMD ["node", "dist/index.js"]
```

### Health Check

```typescript
// Express health check routes
app.get('/health/live', (req, res) => {
  res.status(200).json({ status: 'ok' });
});

app.get('/health/ready', async (req, res) => {
  const dbHealthy = await checkDatabaseConnection();
  const redisHealthy = await checkRedisConnection();
  
  if (dbHealthy && redisHealthy) {
    res.status(200).json({ status: 'ready' });
  } else {
    res.status(503).json({ status: 'not ready' });
  }
});
```

## Performance Considerations

### Database Connection Pooling

```typescript
const pool = new Pool({
  connectionString: config.database.url,
  min: 2,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});
```

### Redis Connection

```typescript
const redis = new Redis(config.redis.url, {
  maxRetriesPerRequest: 3,
  enableReadyCheck: true,
  lazyConnect: true
});
```

### Response Time Targets

- Registration: < 500ms (p95)
- Login: < 300ms (p95)
- Token refresh: < 100ms (p95)
- Get user: < 50ms (p95)
- Health check: < 100ms (p95)

## Monitoring and Observability

### Metrics

```typescript
// Prometheus metrics
- auth_requests_total{method, endpoint, status}
- auth_request_duration_seconds{method, endpoint}
- auth_login_attempts_total{status}
- auth_token_generations_total{type}
- auth_rate_limit_exceeded_total{endpoint}
```

### Logging

```typescript
// Structured logging with Winston
logger.info('User logged in successfully', {
  traceId: 'uuid',
  userId: 'uuid',
  email: 'user@example.com',
  ip: '192.168.1.1',
  timestamp: new Date().toISOString()
});
```
