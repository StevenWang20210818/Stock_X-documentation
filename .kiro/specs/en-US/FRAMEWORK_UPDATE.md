# Framework Update - Fastify → Express

## 更新说明

根据你的要求，我已将 Auth Service 和 User Service 的框架从 **Fastify** 更新为 **Express**。

## 更新的文件

### 1. Auth Service
- ✅ `.kiro/specs/services/auth-service/design.md`
  - 技术栈：Fastify 4.x → Express 4.x
  - 日志：Pino → Winston
  - 验证：Zod → express-validator
  - 更新了代码示例和中间件

- ✅ `.kiro/specs/services/auth-service/tasks.md`
  - 更新了依赖安装任务
  - Express, express-validator, winston

### 2. User Service
- ✅ `.kiro/specs/services/user-service/design.md`
  - 技术栈：Fastify 4.x → Express 4.x
  - 日志：Pino → Winston
  - 验证：Zod → express-validator
  - 更新了代码示例

- ✅ `.kiro/specs/services/user-service/tasks.md`
  - 更新了依赖安装任务
  - Express, express-validator, winston

### 3. 总体文档
- ✅ `PROJECT_SPECS_SUMMARY.md`
- ✅ `.kiro/specs/README.md`
- ✅ `.kiro/specs/QUICK_START.md`

## 技术栈对比

### 之前 (Fastify)
```json
{
  "framework": "Fastify 4.x",
  "validation": "Zod",
  "logging": "Pino",
  "特点": "高性能，内置 schema 验证"
}
```

### 现在 (Express)
```json
{
  "framework": "Express 4.x",
  "validation": "express-validator",
  "logging": "Winston",
  "特点": "成熟稳定，生态丰富，你更熟悉"
}
```

## 主要变化

### 1. 应用初始化

**Fastify**:
```typescript
import Fastify from 'fastify';
const app = Fastify({ logger: true });
```

**Express**:
```typescript
import express from 'express';
import winston from 'winston';
const app = express();
```

### 2. 路由定义

**Fastify**:
```typescript
app.post('/auth/login', async (request, reply) => {
  return reply.status(200).send({ token });
});
```

**Express**:
```typescript
app.post('/auth/login', async (req, res) => {
  return res.status(200).json({ token });
});
```

### 3. 验证

**Fastify (Zod)**:
```typescript
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
});
```

**Express (express-validator)**:
```typescript
import { body, validationResult } from 'express-validator';

app.post('/auth/login',
  body('email').isEmail(),
  body('password').isLength({ min: 8 }),
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    // ...
  }
);
```

### 4. 错误处理

**Fastify**:
```typescript
app.setErrorHandler((error, request, reply) => {
  reply.status(500).send({ error: error.message });
});
```

**Express**:
```typescript
app.use((error, req, res, next) => {
  res.status(500).json({ error: error.message });
});
```

### 5. 日志

**Fastify (Pino)**:
```typescript
request.log.info('User logged in');
```

**Express (Winston)**:
```typescript
logger.info('User logged in', { userId, timestamp });
```

## 依赖包更新

### Auth Service & User Service

**需要安装**:
```bash
npm install express
npm install express-validator
npm install winston
npm install morgan  # HTTP request logger
npm install helmet  # Security headers
npm install cors
npm install compression
```

**开发依赖**:
```bash
npm install -D @types/express
npm install -D @types/morgan
npm install -D @types/cors
npm install -D @types/compression
```

## 性能对比

| 特性 | Fastify | Express |
|------|---------|---------|
| 请求/秒 | ~30,000 | ~15,000 |
| 学习曲线 | 中等 | 简单 |
| 生态系统 | 较新 | 非常成熟 |
| TypeScript | 原生支持 | 需要 @types |
| 中间件 | 插件系统 | 标准中间件 |
| 你的熟悉度 | 不熟悉 | **熟悉** ✅ |

## 为什么选择 Express？

✅ **你更熟悉** - 这是最重要的原因
✅ **生态成熟** - 大量中间件和教程
✅ **社区支持** - 遇到问题容易找到解决方案
✅ **稳定可靠** - 经过多年验证
✅ **性能足够** - 对于大多数应用场景完全够用

## 注意事项

### 1. 中间件顺序很重要

```typescript
// 正确的顺序
app.use(express.json());           // 1. Body parser
app.use(express.urlencoded());     // 2. URL encoded
app.use(morgan('combined'));       // 3. Logger
app.use(helmet());                 // 4. Security
app.use(cors());                   // 5. CORS
app.use(compression());            // 6. Compression

// 路由
app.use('/auth', authRoutes);      // 7. Routes

// 错误处理（必须最后）
app.use(errorHandler);             // 8. Error handler
```

### 2. 异步错误处理

Express 需要手动处理异步错误：

```typescript
// 使用 express-async-errors 包
import 'express-async-errors';

// 或者手动 try-catch
app.post('/auth/login', async (req, res, next) => {
  try {
    const result = await authService.login(req.body);
    res.json(result);
  } catch (error) {
    next(error);  // 传递给错误处理中间件
  }
});
```

### 3. 请求验证

使用 express-validator：

```typescript
import { body, validationResult } from 'express-validator';

const validateLogin = [
  body('email').isEmail().normalizeEmail(),
  body('password').isLength({ min: 8 }),
  (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    next();
  }
];

app.post('/auth/login', validateLogin, loginController);
```

## 迁移检查清单

- [x] 更新 Auth Service design.md
- [x] 更新 Auth Service tasks.md
- [x] 更新 User Service design.md
- [x] 更新 User Service tasks.md
- [x] 更新总体文档
- [x] 更新快速开始指南
- [ ] 开始实现（你的下一步）

## 下一步

现在你可以开始实现了！

1. 打开 `.kiro/specs/services/auth-service/tasks.md`
2. 点击第一个任务的 "Start task"
3. Kiro 会使用 Express 框架来实现

所有代码示例和指导都已更新为 Express！🚀

---

**更新日期**: 2025-01-15
**状态**: ✅ 完成
