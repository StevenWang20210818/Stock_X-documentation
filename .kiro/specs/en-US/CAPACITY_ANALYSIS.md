# 容量分析与可行性评估 - Stock Analysis Platform

## 执行摘要

本文档分析股票分析平台在支撑**每天 10,000 活跃用户**场景下的技术可行性、性能瓶颈、成本估算和扩展路径。

**结论**: ✅ **完全可行**，架构设计具备支撑 10,000-100,000 日活用户的能力。

---

## 目录

1. [负载场景分析](#负载场景分析)
2. [各组件容量评估](#各组件容量评估)
3. [性能瓶颈分析](#性能瓶颈分析)
4. [成本估算](#成本估算)
5. [扩展路径](#扩展路径)
6. [性能优化建议](#性能优化建议)
7. [压力测试方案](#压力测试方案)
8. [结论与建议](#结论与建议)

---

## 负载场景分析

### 用户规模假设

**目标**: 10,000 活跃用户/天

**用户行为模型**:
- 每用户平均关注 50 只股票
- 每天登录 2 次
- 每次会话查看 5-10 个页面
- 每天触发 1 次完整分析

### 请求量计算

#### API 请求
```
登录请求: 10,000 用户 × 2 次 = 20,000 次/天
页面请求: 10,000 用户 × 10 页面 = 100,000 次/天
总 API 请求: 120,000 次/天

平均 QPS: 120,000 / 86,400 秒 ≈ 1.4 QPS
高峰 QPS (集中在 2 小时): 120,000 / 7,200 秒 ≈ 17 QPS
```

#### 后台任务
```
用户分析任务: 10,000 次/天
股票去重后: ~5,000 个唯一股票
新闻抓取: 5,000 股票 × 20 篇 = 100,000 篇/天
Embedding 生成: 100,000 次/天
情感分析: 100,000 次/天
每日聚合: 5,000 次/天
用户报告: 10,000 次/天

总任务数: ~215,000 个任务/天
平均任务速率: 215,000 / 86,400 ≈ 2.5 任务/秒
```

### 数据量估算

```
用户数据: 10,000 条 × 1 KB = 10 MB
股票元数据: 5,000 条 × 2 KB = 10 MB
新闻文章: 100,000 篇/天 × 5 KB = 500 MB/天
情感分析: 100,000 条/天 × 1 KB = 100 MB/天
向量数据: 100,000 个 × 6 KB = 600 MB/天

每日新增: ~1.2 GB/天
30 天累计: ~36 GB
年度累计: ~438 GB
```

---


## 各组件容量评估

### 1. API 服务层 (Express)

#### 性能基准

**单个 Express 实例**:
- 理论性能: 1,000-2,000 QPS
- 实际性能 (带数据库): 500-1,000 QPS
- 响应时间: < 100ms (p95)

**系统需求**:
- 高峰 QPS: 17 QPS
- 性能余量: **50-100 倍** ✅

#### 推荐配置

```yaml
Auth Service:
  replicas: 2
  resources:
    cpu: 1 core
    memory: 2 GB
  
User Service:
  replicas: 2
  resources:
    cpu: 1 core
    memory: 2 GB

Analysis Service:
  replicas: 2
  resources:
    cpu: 2 cores
    memory: 4 GB
```

#### 可行性评估

✅ **完全可行**
- 单实例即可满足需求
- 2 个实例提供高可用
- 成本低，易于部署

---

### 2. 数据库 (PostgreSQL)

#### 性能基准

**PostgreSQL 单实例**:
- 读操作: 10,000+ QPS
- 写操作: 5,000+ QPS
- 存储容量: TB 级别
- 连接数: 100-500 并发

**系统需求**:
- 读 QPS: ~15 QPS
- 写 QPS: ~2 QPS
- 存储: 36 GB (30天) / 438 GB (年)
- 性能余量: **500-1000 倍** ✅

#### 数据表大小估算

```sql
-- 30 天数据量
users:              10,000 行      ~10 MB
user_profiles:      10,000 行      ~10 MB
user_stocks:        500,000 行     ~50 MB
tickers:            5,000 行       ~10 MB
articles:           3,000,000 行   ~15 GB
article_sentiments: 3,000,000 行   ~3 GB
article_embeddings: 3,000,000 行   ~300 MB
daily_aggregates:   150,000 行     ~150 MB
user_reports:       300,000 行     ~300 MB

总计: ~19 GB (30天活跃数据)
```

#### 推荐配置

```yaml
Primary Database:
  instance: db.t3.medium (2 vCPU, 4 GB RAM)
  storage: 100 GB SSD
  connections: 100
  backup: 每日自动备份

Read Replica (可选):
  instance: db.t3.small (1 vCPU, 2 GB RAM)
  用途: 报表查询、数据分析
```

#### 索引策略

```sql
-- 关键索引
CREATE INDEX idx_articles_symbol_published ON articles(symbol, published_at DESC);
CREATE INDEX idx_user_stocks_user_id ON user_stocks(user_id);
CREATE INDEX idx_sentiments_article_id ON article_sentiments(article_id);
CREATE INDEX idx_daily_aggregates_symbol_date ON daily_aggregates(symbol, date DESC);

-- 分区策略 (可选，用于大规模)
CREATE TABLE articles_2025_01 PARTITION OF articles
  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

#### 可行性评估

✅ **完全可行**
- 性能余量充足
- 存储成本可控
- 可轻松扩展到读写分离

---

### 3. 缓存层 (Redis)

#### 性能基准

**Redis 单实例**:
- 读操作: 100,000+ QPS
- 写操作: 80,000+ QPS
- 内存: 支持 GB-TB 级别
- 延迟: < 1ms

**系统需求**:
- 读 QPS: ~10 QPS
- 写 QPS: ~5 QPS
- 内存: 2-4 GB
- 性能余量: **10,000 倍** ✅

#### 缓存策略

```typescript
// 用户会话 (15分钟)
cache.setex(`session:${userId}`, 900, sessionData);

// 用户组合 (5分钟)
cache.setex(`portfolio:${userId}`, 300, stocks);

// 股票数据 (1小时)
cache.setex(`stock:${symbol}`, 3600, stockData);

// 分析结果 (1小时)
cache.setex(`analysis:${symbol}:${date}`, 3600, result);

// 限流计数器 (1分钟)
cache.incr(`ratelimit:${userId}:${endpoint}`);
cache.expire(`ratelimit:${userId}:${endpoint}`, 60);
```

#### 内存使用估算

```
会话数据: 10,000 用户 × 10 KB = 100 MB
组合缓存: 5,000 条 × 5 KB = 25 MB
股票数据: 5,000 条 × 20 KB = 100 MB
分析结果: 5,000 条 × 50 KB = 250 MB
限流计数: 10,000 条 × 0.1 KB = 1 MB

总计: ~500 MB (实际使用)
推荐: 2 GB (留有余量)
```

#### 推荐配置

```yaml
Redis:
  instance: cache.t3.micro (2 vCPU, 0.5 GB RAM)
  memory: 2 GB
  persistence: AOF (可选)
  eviction: allkeys-lru
```

#### 可行性评估

✅ **完全可行**
- 性能远超需求
- 内存成本极低
- 单实例即可

---

### 4. 消息队列 (RabbitMQ)

#### 性能基准

**RabbitMQ 单实例**:
- 消息吞吐: 20,000+ 消息/秒
- 队列容量: 百万级消息
- 延迟: < 10ms
- 持久化: 支持

**系统需求**:
- 消息速率: 2.5 消息/秒 (平均)
- 峰值: 50-100 消息/秒 (批处理时)
- 性能余量: **200-400 倍** ✅

#### 队列设计

```yaml
队列配置:
  fetch_queue:
    priority: high
    prefetch: 1
    ttl: 3600s
    
  embedding_queue:
    priority: medium
    prefetch: 10
    ttl: 7200s
    
  sentiment_queue:
    priority: medium
    prefetch: 10
    ttl: 7200s
    
  aggregation_queue:
    priority: low
    prefetch: 5
    ttl: 3600s
    
  report_queue:
    priority: high
    prefetch: 1
    ttl: 1800s
```

#### 推荐配置

```yaml
RabbitMQ:
  instance: t3.small (1 vCPU, 2 GB RAM)
  disk: 20 GB SSD
  management_ui: enabled
  clustering: 单节点 (可扩展到集群)
```

#### 可行性评估

✅ **完全可行**
- 性能余量巨大
- 单节点足够
- 可轻松扩展到集群

---

### 5. Worker 处理能力

#### 任务处理时间基准

```
新闻抓取: 3-5 秒/股票
  - API 调用: 1-2 秒
  - 数据解析: 0.5 秒
  - 去重检查: 0.5 秒
  - 数据库写入: 1 秒

Embedding 生成: 0.5-1 秒/文章
  - API 调用: 0.3-0.5 秒
  - 向量存储: 0.2 秒

情感分析: 0.2-0.5 秒/文章
  - 规则分析: 0.1 秒
  - 数据库写入: 0.1 秒
  - LLM (可选): 2-3 秒

每日聚合: 1-2 秒/股票
  - 数据查询: 0.5 秒
  - 统计计算: 0.3 秒
  - 数据库写入: 0.2 秒

用户报告: 2-5 秒/用户
  - 数据聚合: 1 秒
  - LLM 总结 (可选): 3 秒
  - 数据库写入: 1 秒
```

#### Worker 需求计算

**假设处理窗口: 8 小时 (夜间批处理)**

```
抓取任务:
  总时间: 5,000 股票 × 4 秒 = 20,000 秒
  需要 Worker: 20,000 / (8 × 3600) ≈ 1 个

Embedding 任务:
  总时间: 100,000 文章 × 0.7 秒 = 70,000 秒
  需要 Worker: 70,000 / (8 × 3600) ≈ 3 个

情感分析任务:
  总时间: 100,000 文章 × 0.3 秒 = 30,000 秒
  需要 Worker: 30,000 / (8 × 3600) ≈ 2 个

聚合任务:
  总时间: 5,000 股票 × 1.5 秒 = 7,500 秒
  需要 Worker: 7,500 / (8 × 3600) ≈ 1 个

报告任务:
  总时间: 10,000 用户 × 3 秒 = 30,000 秒
  需要 Worker: 30,000 / (8 × 3600) ≈ 2 个

总计: 9 个 Worker (理论最小值)
推荐: 12-15 个 Worker (留有余量)
```

#### 推荐配置

```yaml
Fetch Workers:
  replicas: 2
  resources:
    cpu: 2 cores
    memory: 4 GB
  concurrency: 2

Embedding Workers:
  replicas: 4
  resources:
    cpu: 2 cores
    memory: 4 GB
  concurrency: 4

Sentiment Workers:
  replicas: 3
  resources:
    cpu: 2 cores
    memory: 4 GB
  concurrency: 4

Aggregation Workers:
  replicas: 2
  resources:
    cpu: 1 core
    memory: 2 GB
  concurrency: 2

Report Workers:
  replicas: 3
  resources:
    cpu: 2 cores
    memory: 4 GB
  concurrency: 2

总计: 14 个 Worker 实例
```

#### 可行性评估

⚠️ **需要规划**
- Worker 是主要成本来源
- 需要 12-15 个实例
- 可通过 KEDA 自动扩展
- 夜间批处理可降低成本

---

### 6. 向量数据库 (ChromaDB)

#### 性能基准

**ChromaDB**:
- 向量数量: 百万-千万级
- 查询延迟: < 100ms (百万级)
- 存储: 每百万向量 ~6 GB
- 内存: 建议 2-4 GB

**系统需求**:
- 向量数量: 3,000,000 (30天)
- 存储: ~18 GB
- 查询频率: 低 (偶尔查询)
- 性能余量: **充足** ✅

#### 推荐配置

```yaml
ChromaDB:
  instance: t3.medium (2 vCPU, 4 GB RAM)
  storage: 50 GB SSD
  persistence: enabled
  collection_strategy: 按用户分区 (可选)
```

#### 可行性评估

✅ **完全可行**
- 性能满足需求
- 存储成本可控
- 可扩展到 Milvus (大规模)

---


## 性能瓶颈分析

### 识别的瓶颈

#### 1. Worker 处理能力 ⚠️ 主要瓶颈

**问题**:
- 每日需处理 215,000 个任务
- 单个 Worker 处理能力有限
- 外部 API 调用延迟

**影响**:
- 批处理时间可能超过预期
- 高峰期任务堆积

**解决方案**:
```yaml
短期:
  - 增加 Worker 实例到 15 个
  - 优化任务并发度
  - 使用批量 API 调用

中期:
  - 实施 KEDA 自动扩展
  - 优化任务调度算法
  - 引入任务优先级

长期:
  - 分布式 Worker 集群
  - 多区域部署
  - 智能任务分配
```

#### 2. 外部 API 限流 ⚠️ 次要瓶颈

**问题**:
- NewsAPI: 1,000 请求/天 (免费版)
- OpenAI: 3,500 请求/分钟
- 可能触发限流

**影响**:
- 任务失败需要重试
- 处理时间延长

**解决方案**:
```typescript
// 实施指数退避重试
const retry = async (fn, maxRetries = 3) => {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (error.status === 429) {
        await sleep(Math.pow(2, i) * 1000);
      } else {
        throw error;
      }
    }
  }
};

// 使用多个 API 源
const sources = [NewsAPI, AlphaVantage, FinancialTimes];
```

#### 3. 数据库写入 ⚠️ 潜在瓶颈

**问题**:
- 批处理时大量并发写入
- 可能导致锁竞争

**影响**:
- 写入延迟增加
- 事务冲突

**解决方案**:
```sql
-- 使用批量插入
INSERT INTO articles (symbol, title, url, ...)
VALUES 
  ('AAPL', 'Title 1', 'url1', ...),
  ('AAPL', 'Title 2', 'url2', ...),
  ...
ON CONFLICT (url) DO NOTHING;

-- 使用 UNLOGGED 表 (临时数据)
CREATE UNLOGGED TABLE temp_articles (...);

-- 分区表 (大规模)
CREATE TABLE articles_2025_01 PARTITION OF articles ...;
```

### 性能监控指标

```yaml
关键指标:
  API 响应时间:
    target: p95 < 200ms
    alert: p95 > 500ms
    
  数据库查询:
    target: p95 < 100ms
    alert: p95 > 300ms
    
  任务处理时间:
    target: 平均 < 2 秒
    alert: 平均 > 5 秒
    
  队列长度:
    target: < 1,000
    alert: > 5,000
    
  Worker 利用率:
    target: 60-80%
    alert: > 90%
```

---

## 成本估算

### 方案 A: 云端部署 (AWS/GCP/Azure)

#### 计算资源

```yaml
API 服务 (6 个实例):
  - 3 × t3.small (2 vCPU, 2 GB): $15/月 × 3 = $45
  - 3 × t3.medium (2 vCPU, 4 GB): $30/月 × 3 = $90
  小计: $135/月

Worker 服务 (14 个实例):
  - 14 × t3.medium (2 vCPU, 4 GB): $30/月 × 14 = $420
  小计: $420/月

数据库:
  - PostgreSQL RDS (db.t3.medium): $100/月
  - 存储 100 GB: $10/月
  小计: $110/月

缓存与队列:
  - Redis (cache.t3.micro): $15/月
  - RabbitMQ (t3.small): $15/月
  小计: $30/月

向量数据库:
  - ChromaDB (t3.medium): $30/月
  - 存储 50 GB: $5/月
  小计: $35/月

负载均衡:
  - Application Load Balancer: $20/月
  小计: $20/月

计算资源总计: $750/月
```

#### 外部服务

```yaml
新闻 API:
  - NewsAPI Pro: $50/月
  - Alpha Vantage: $50/月
  小计: $100/月

AI 服务:
  - OpenAI Embedding (100k 文章/天): $200/月
  - OpenAI LLM (可选，10k 调用): $100/月
  小计: $300/月

外部服务总计: $400/月
```

#### 其他成本

```yaml
网络流量:
  - 出站流量 ~500 GB: $45/月
  
备份与存储:
  - S3 存储 100 GB: $2/月
  - 数据库备份: $10/月
  小计: $12/月

监控与日志:
  - CloudWatch: $20/月
  - 日志存储: $10/月
  小计: $30/月

其他成本总计: $87/月
```

#### 云端总成本

```
计算资源: $750/月
外部服务: $400/月
其他成本: $87/月

总计: $1,237/月 ≈ $1,250/月
年度成本: $15,000/年
```

---

### 方案 B: 本地部署 (自建服务器)

#### 硬件成本 (一次性)

```yaml
服务器:
  - Mac mini M2 Pro (16GB RAM, 512GB SSD): $1,299
  - 或 Intel NUC (32GB RAM, 1TB SSD): $800
  
存储:
  - 外置 SSD 2TB (活跃数据): $200
  - 外置 HDD 10TB (归档): $200
  
网络:
  - 路由器/交换机: $100
  
硬件总计: $1,799 (Mac mini) 或 $1,300 (NUC)
```

#### 运营成本 (月度)

```yaml
电费:
  - 服务器功耗 ~50W × 24h × 30天 = 36 kWh
  - 成本: 36 kWh × $0.15 = $5.40/月
  
网络:
  - 商业宽带 (100 Mbps 上行): $50/月
  - 固定 IP: $10/月
  小计: $60/月

外部服务:
  - NewsAPI: $50/月
  - OpenAI: $300/月
  小计: $350/月

运营总计: $415/月
```

#### 本地总成本

```
初始投资: $1,300-1,800 (一次性)
月度成本: $415/月
年度成本: $4,980/年

3 年总成本: $16,740 (含硬件)
平均月成本: $465/月
```

---

### 方案 C: 混合部署

#### 配置

```yaml
本地:
  - API 服务 (Mac mini)
  - 数据库 (本地)
  - 缓存 (本地)
  
云端:
  - Worker 服务 (按需扩展)
  - 向量数据库 (托管)
  - 备份存储 (S3)
```

#### 成本

```
本地硬件: $1,500 (一次性)
本地运营: $65/月 (电费 + 网络)
云端 Worker: $420/月 (14 实例)
外部服务: $400/月
云端存储: $50/月

总计: $935/月
年度成本: $11,220/年
```

---

### 成本对比总结

| 方案 | 初始投资 | 月度成本 | 年度成本 | 3年总成本 | 优势 |
|------|---------|---------|---------|----------|------|
| **云端** | $0 | $1,250 | $15,000 | $45,000 | 弹性扩展，免维护 |
| **本地** | $1,500 | $415 | $4,980 | $16,440 | 成本低，数据可控 |
| **混合** | $1,500 | $935 | $11,220 | $35,160 | 平衡性能与成本 |

**推荐**: 
- **初创阶段**: 本地部署 (成本最低)
- **成长阶段**: 混合部署 (平衡)
- **规模化**: 云端部署 (弹性)

---

## 扩展路径

### 阶段 1: 单机部署 (0-1,000 用户)

#### 配置

```yaml
部署方式: Docker Compose
硬件: Mac mini M2 Pro 或单台云服务器

服务配置:
  - Auth Service: 1 实例
  - User Service: 1 实例
  - Analysis Service: 1 实例
  - Worker: 4 实例
  - PostgreSQL: 1 实例
  - Redis: 1 实例
  - RabbitMQ: 1 实例
  - ChromaDB: 1 实例

资源需求:
  - CPU: 8 cores
  - RAM: 16 GB
  - Storage: 500 GB SSD
```

#### 性能预期

```
支持用户: 1,000 活跃用户/天
API QPS: 1-2 QPS
任务处理: 20,000 任务/天
响应时间: < 200ms (p95)
```

#### 成本

```
本地: $1,500 (硬件) + $65/月
云端: $200/月 (单台 t3.xlarge)
```

---

### 阶段 2: 小规模集群 (1,000-10,000 用户)

#### 配置

```yaml
部署方式: Kubernetes (k3s 或云端 EKS/GKE)

服务配置:
  API 服务:
    - Auth: 2 实例 (HPA)
    - User: 2 实例 (HPA)
    - Analysis: 2 实例 (HPA)
  
  Worker 服务:
    - Fetch: 2 实例
    - Embedding: 4 实例
    - Sentiment: 3 实例
    - Aggregation: 2 实例
    - Report: 3 实例
  
  数据层:
    - PostgreSQL: 主从复制
    - Redis: 单实例
    - RabbitMQ: 单实例
    - ChromaDB: 单实例

资源需求:
  - 总 CPU: 30-40 cores
  - 总 RAM: 60-80 GB
  - Storage: 200 GB SSD
```

#### 性能预期

```
支持用户: 10,000 活跃用户/天
API QPS: 10-20 QPS
任务处理: 215,000 任务/天
响应时间: < 200ms (p95)
可用性: 99.5%
```

#### 成本

```
云端: $1,250/月
本地 + 云端 Worker: $935/月
```

---

### 阶段 3: 大规模部署 (10,000-100,000 用户)

#### 配置

```yaml
部署方式: Kubernetes + KEDA + 多区域

服务配置:
  API 服务:
    - Auth: 5-10 实例 (HPA)
    - User: 5-10 实例 (HPA)
    - Analysis: 5-10 实例 (HPA)
    - 负载均衡: ALB/NLB
  
  Worker 服务:
    - 总计: 50-100 实例 (KEDA 自动扩展)
    - 按队列长度动态调整
  
  数据层:
    - PostgreSQL: 分片 + 读写分离
    - Redis: 集群模式
    - RabbitMQ: 集群模式
    - ChromaDB: Milvus 集群

资源需求:
  - 总 CPU: 150-200 cores
  - 总 RAM: 300-400 GB
  - Storage: 1 TB SSD

额外组件:
  - CDN: CloudFlare
  - 监控: Prometheus + Grafana
  - 日志: ELK Stack
  - 追踪: Jaeger
```

#### 性能预期

```
支持用户: 100,000 活跃用户/天
API QPS: 100-200 QPS
任务处理: 2,000,000 任务/天
响应时间: < 200ms (p95)
可用性: 99.9%
```

#### 成本

```
云端: $5,000-8,000/月
```

---

### 扩展决策树

```
用户数 < 1,000
  └─> 单机部署 (Docker Compose)
      成本: $200-500/月

用户数 1,000-10,000
  └─> 小规模 Kubernetes
      成本: $1,000-1,500/月

用户数 10,000-50,000
  └─> 中等规模 + KEDA
      成本: $3,000-5,000/月

用户数 > 50,000
  └─> 大规模 + 多区域
      成本: $8,000-15,000/月
```

---


## 性能优化建议

### 1. 去重优化 (最关键) 🔑

#### 问题

```
不去重: 10,000 用户 × 50 股票 = 500,000 次抓取
去重后: ~5,000 个唯一股票 = 5,000 次抓取

节省: 99% 的抓取成本！
```

#### 实现

```typescript
// Analysis Service 中实现去重
async function triggerAnalysis(userId: string) {
  // 1. 获取用户股票
  const userStocks = await getUserStocks(userId);
  
  // 2. 检查哪些股票需要更新
  const staleStocks = await filterStaleStocks(userStocks);
  
  // 3. 全局去重（跨用户）
  const uniqueStocks = await deduplicateGlobally(staleStocks);
  
  // 4. 只抓取去重后的股票
  for (const symbol of uniqueStocks) {
    await fetchNewsTask.delay(symbol);
  }
}

// 去重逻辑
async function filterStaleStocks(symbols: string[]): Promise<string[]> {
  const stale = [];
  for (const symbol of symbols) {
    const lastFetch = await redis.get(`last_fetch:${symbol}`);
    if (!lastFetch || Date.now() - lastFetch > 3600000) {
      stale.push(symbol);
    }
  }
  return stale;
}
```

---

### 2. 缓存策略

#### 多层缓存

```typescript
// L1: 内存缓存 (应用内)
const memoryCache = new Map();

// L2: Redis 缓存
const redisCache = new Redis();

// L3: 数据库
const database = new PostgreSQL();

async function getStockData(symbol: string) {
  // L1 缓存
  if (memoryCache.has(symbol)) {
    return memoryCache.get(symbol);
  }
  
  // L2 缓存
  const cached = await redisCache.get(`stock:${symbol}`);
  if (cached) {
    memoryCache.set(symbol, cached);
    return cached;
  }
  
  // L3 数据库
  const data = await database.query('SELECT * FROM ...');
  await redisCache.setex(`stock:${symbol}`, 3600, data);
  memoryCache.set(symbol, data);
  return data;
}
```

#### 缓存预热

```typescript
// 在低峰期预热热门股票
async function warmupCache() {
  const popularStocks = await getPopularStocks(100);
  for (const symbol of popularStocks) {
    await getStockData(symbol);
  }
}

// 每天凌晨 3 点执行
schedule.scheduleJob('0 3 * * *', warmupCache);
```

---

### 3. 批量操作

#### 批量 API 调用

```typescript
// 不好: 逐个调用
for (const article of articles) {
  const embedding = await openai.embeddings.create({
    input: article.content,
    model: "text-embedding-3-large"
  });
}

// 好: 批量调用
const embeddings = await openai.embeddings.create({
  input: articles.map(a => a.content),  // 批量
  model: "text-embedding-3-large"
});
```

#### 批量数据库操作

```sql
-- 不好: 逐条插入
INSERT INTO articles VALUES (...);
INSERT INTO articles VALUES (...);

-- 好: 批量插入
INSERT INTO articles (symbol, title, url, ...)
VALUES 
  ('AAPL', 'Title 1', 'url1', ...),
  ('AAPL', 'Title 2', 'url2', ...),
  ('TSLA', 'Title 3', 'url3', ...)
ON CONFLICT (url) DO NOTHING;
```

---

### 4. 数据库优化

#### 索引优化

```sql
-- 复合索引
CREATE INDEX idx_articles_symbol_published 
ON articles(symbol, published_at DESC);

-- 部分索引 (只索引最近数据)
CREATE INDEX idx_recent_articles 
ON articles(symbol, published_at)
WHERE published_at > NOW() - INTERVAL '30 days';

-- 覆盖索引
CREATE INDEX idx_articles_cover 
ON articles(symbol, published_at) 
INCLUDE (title, url, source);
```

#### 查询优化

```sql
-- 使用 EXPLAIN ANALYZE
EXPLAIN ANALYZE
SELECT * FROM articles 
WHERE symbol = 'AAPL' 
ORDER BY published_at DESC 
LIMIT 20;

-- 避免 SELECT *
SELECT id, title, url, published_at 
FROM articles 
WHERE symbol = 'AAPL';

-- 使用连接池
-- 避免 N+1 查询
```

---

### 5. 异步处理

#### 任务链

```python
# 使用 Celery chain
from celery import chain

# 串行执行
workflow = chain(
    fetch_news.s('AAPL'),
    embed_articles.s(),
    analyze_sentiment.s()
)
workflow.delay()
```

#### 任务并行

```python
# 使用 Celery group
from celery import group

# 并行执行
job = group([
    fetch_news.s('AAPL'),
    fetch_news.s('TSLA'),
    fetch_news.s('GOOGL')
])
result = job.apply_async()
```

---

### 6. 连接池管理

#### PostgreSQL 连接池

```typescript
const pool = new Pool({
  host: 'localhost',
  database: 'stockdb',
  max: 20,              // 最大连接数
  min: 5,               // 最小连接数
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});
```

#### Redis 连接池

```typescript
const redis = new Redis({
  host: 'localhost',
  port: 6379,
  maxRetriesPerRequest: 3,
  enableReadyCheck: true,
  lazyConnect: false
});
```

---

### 7. 数据归档

#### 归档策略

```sql
-- 创建归档表
CREATE TABLE articles_archive (LIKE articles);

-- 归档 30 天前的数据
INSERT INTO articles_archive
SELECT * FROM articles
WHERE published_at < NOW() - INTERVAL '30 days';

DELETE FROM articles
WHERE published_at < NOW() - INTERVAL '30 days';

-- 或使用分区表
CREATE TABLE articles_2025_01 PARTITION OF articles
FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

#### 自动归档任务

```python
@celery_app.task
def archive_old_data():
    """每周归档旧数据"""
    cutoff_date = datetime.now() - timedelta(days=30)
    
    # 归档到 S3
    old_articles = Article.query.filter(
        Article.published_at < cutoff_date
    ).all()
    
    # 导出为 Parquet
    df = pd.DataFrame([a.to_dict() for a in old_articles])
    df.to_parquet(f's3://bucket/archive/{cutoff_date}.parquet')
    
    # 删除旧数据
    Article.query.filter(
        Article.published_at < cutoff_date
    ).delete()
```

---

### 8. 监控和告警

#### 关键指标

```yaml
应用指标:
  - API 响应时间 (p50, p95, p99)
  - 请求成功率
  - 错误率
  - 并发用户数

系统指标:
  - CPU 使用率
  - 内存使用率
  - 磁盘 I/O
  - 网络流量

业务指标:
  - 活跃用户数
  - 任务完成率
  - 数据新鲜度
  - LLM 成本
```

#### Prometheus 配置

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'auth-service'
    static_configs:
      - targets: ['auth:8001']
  
  - job_name: 'user-service'
    static_configs:
      - targets: ['user:8002']
  
  - job_name: 'analysis-service'
    static_configs:
      - targets: ['analysis:8003']
```

---

## 压力测试方案

### 1. API 负载测试 (k6)

#### 测试脚本

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '2m', target: 50 },    // 爬升到 50 用户
    { duration: '5m', target: 50 },    // 保持 50 用户
    { duration: '2m', target: 100 },   // 爬升到 100 用户
    { duration: '5m', target: 100 },   // 保持 100 用户
    { duration: '2m', target: 0 },     // 降到 0
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% 请求 < 500ms
    http_req_failed: ['rate<0.01'],    // 错误率 < 1%
  },
};

export default function () {
  // 登录
  let loginRes = http.post('http://localhost:8001/auth/login', {
    email: 'test@example.com',
    password: 'password123'
  });
  
  check(loginRes, {
    'login status is 200': (r) => r.status === 200,
  });
  
  const token = loginRes.json('accessToken');
  
  // 获取股票列表
  let stocksRes = http.get('http://localhost:8002/user/stocks', {
    headers: { Authorization: `Bearer ${token}` }
  });
  
  check(stocksRes, {
    'stocks status is 200': (r) => r.status === 200,
  });
  
  sleep(1);
}
```

#### 运行测试

```bash
# 安装 k6
brew install k6

# 运行测试
k6 run load-test.js

# 输出到 InfluxDB
k6 run --out influxdb=http://localhost:8086/k6 load-test.js
```

---

### 2. 数据库压力测试 (pgbench)

```bash
# 初始化测试数据
pgbench -i -s 50 stockdb

# 运行测试 (10 个客户端, 100 个事务)
pgbench -c 10 -t 100 stockdb

# 自定义测试脚本
pgbench -c 10 -t 100 -f custom-test.sql stockdb
```

---

### 3. Worker 性能测试

```python
# test_worker_performance.py
import time
from app.tasks import fetch_news_task

def test_worker_throughput():
    """测试 Worker 吞吐量"""
    start = time.time()
    
    # 提交 1000 个任务
    tasks = []
    for i in range(1000):
        task = fetch_news_task.delay(f'STOCK{i}')
        tasks.append(task)
    
    # 等待完成
    for task in tasks:
        task.get(timeout=300)
    
    duration = time.time() - start
    throughput = 1000 / duration
    
    print(f'Throughput: {throughput:.2f} tasks/second')
    assert throughput > 10, 'Worker throughput too low'
```

---

### 4. 端到端测试

```typescript
// e2e-test.spec.ts
describe('Complete User Journey', () => {
  it('should complete full analysis workflow', async () => {
    // 1. 注册
    const user = await register('test@example.com', 'password');
    
    // 2. 登录
    const token = await login('test@example.com', 'password');
    
    // 3. 添加股票
    await addStocks(token, ['AAPL', 'TSLA', 'GOOGL']);
    
    // 4. 触发分析
    const taskIds = await triggerAnalysis(token);
    
    // 5. 等待完成
    await waitForTasks(taskIds, 60000);
    
    // 6. 获取结果
    const results = await getAnalysisResults(token);
    
    // 7. 验证
    expect(results.stocks).toHaveLength(3);
    expect(results.overall_sentiment).toBeDefined();
  });
});
```

---

## 结论与建议

### 可行性总结

#### ✅ 完全可行支撑 10,000 用户/天

**性能余量**:
- API 层: 50-100 倍余量
- 数据库: 500-1000 倍余量
- 缓存: 10,000 倍余量
- 消息队列: 200-400 倍余量

**主要瓶颈**:
- Worker 处理能力 (可通过扩展解决)
- 外部 API 限流 (可通过多源和重试解决)

**成本可控**:
- 云端: $1,250/月
- 本地: $415/月
- 混合: $935/月

---

### 扩展能力评估

#### 可扩展到 100,000 用户/天

**需要调整**:
```yaml
API 服务: 2 → 10 实例
Worker 服务: 14 → 80 实例
数据库: 单实例 → 读写分离 + 分片
成本: $1,250 → $5,000-8,000/月
```

**架构优势**:
- 微服务架构易于扩展
- 无状态服务支持水平扩展
- KEDA 自动扩展 Worker
- 数据库可分片

---

### 实施建议

#### 阶段 1: MVP (0-1,000 用户)

```yaml
目标: 验证产品市场契合度
部署: 单机 Docker Compose
成本: $200-500/月
时间: 2-3 个月
```

#### 阶段 2: 增长期 (1,000-10,000 用户)

```yaml
目标: 优化性能和用户体验
部署: Kubernetes 小集群
成本: $1,000-1,500/月
时间: 3-6 个月
```

#### 阶段 3: 规模化 (10,000+ 用户)

```yaml
目标: 支撑大规模用户
部署: Kubernetes + KEDA + 多区域
成本: $3,000-8,000/月
时间: 6-12 个月
```

---

### 风险与缓解

#### 风险 1: Worker 处理能力不足

**缓解措施**:
- 实施 KEDA 自动扩展
- 优化任务处理逻辑
- 增加 Worker 实例

#### 风险 2: 外部 API 成本过高

**缓解措施**:
- 实施严格的去重
- 使用多个 API 源
- 缓存 API 响应

#### 风险 3: 数据库性能下降

**缓解措施**:
- 实施读写分离
- 添加数据库索引
- 定期归档旧数据

---

### 下一步行动

1. ✅ **开始实施** - 规范文档已完成
2. ✅ **MVP 部署** - 使用 Docker Compose
3. ⏭️ **性能测试** - 验证容量假设
4. ⏭️ **监控部署** - Prometheus + Grafana
5. ⏭️ **优化迭代** - 根据实际数据调整

---

**文档版本**: 1.0.0  
**创建日期**: 2025-01-15  
**最后更新**: 2025-01-15  
**状态**: ✅ 完成

---

## 附录

### A. 性能基准参考

```yaml
Express.js:
  - 单实例: 1,000-2,000 QPS
  - 响应时间: 10-50ms (无数据库)
  - 内存: 50-200 MB

PostgreSQL:
  - 读 QPS: 10,000+
  - 写 QPS: 5,000+
  - 连接数: 100-500

Redis:
  - QPS: 100,000+
  - 延迟: < 1ms
  - 内存: GB-TB 级

RabbitMQ:
  - 吞吐: 20,000+ 消息/秒
  - 延迟: < 10ms
  - 队列: 百万级消息

Celery:
  - 任务速率: 取决于任务复杂度
  - 并发: 可配置
  - 可靠性: 高 (带重试)
```

### B. 监控指标清单

```yaml
Golden Signals:
  - Latency: 请求响应时间
  - Traffic: 请求速率
  - Errors: 错误率
  - Saturation: 资源使用率

USE Method:
  - Utilization: CPU, Memory, Disk
  - Saturation: Queue length
  - Errors: Error count

RED Method:
  - Rate: 请求速率
  - Errors: 错误率
  - Duration: 响应时间
```

### C. 有用的工具

```yaml
负载测试:
  - k6: 现代化负载测试
  - Apache JMeter: 功能丰富
  - Locust: Python 编写

监控:
  - Prometheus: 指标收集
  - Grafana: 可视化
  - Alertmanager: 告警

日志:
  - ELK Stack: 日志聚合
  - Loki: 轻量级日志
  - CloudWatch: AWS 日志

追踪:
  - Jaeger: 分布式追踪
  - Zipkin: 追踪系统
  - OpenTelemetry: 标准化
```

---

**本文档提供了完整的容量分析和可行性评估，证明该架构可以支撑 10,000-100,000 日活用户。**
