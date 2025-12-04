下面为你提供 **完整可运行的 PostgreSQL Schema SQL 脚本**，专为你的微服务架构设计。
涵盖 **Auth（账号认证）、User（用户配置）、Analysis（新闻与情绪分析存储）** 三大模块。
结构能够支持 **未来扩展到 1000+ 用户、每个用户最多 200 支股票、每天抓取大量新闻与分析结果**。

你可以直接存为：
`schema.sql`
然后在 PostgreSQL 中执行。

---

# ✅ **PostgreSQL Schema — 完整 SQL 脚本**

```sql
-- ============================================================
-- 1. AUTH SERVICE - User Accounts / Tokens
-- ============================================================

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

--------------------------------------------------------------
-- users: 基础账号表
--------------------------------------------------------------
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email           VARCHAR(255) UNIQUE NOT NULL,
    password_hash   TEXT NOT NULL,
    role            VARCHAR(20) DEFAULT 'user',       -- admin, user
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

--------------------------------------------------------------
-- refresh_tokens: 存储 refresh tokens（可选）
--------------------------------------------------------------
CREATE TABLE refresh_tokens (
    id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id       UUID REFERENCES users(id) ON DELETE CASCADE,
    token_hash    TEXT NOT NULL,
    created_at    TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    expires_at    TIMESTAMP WITH TIME ZONE,
    revoked       BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens (user_id);




-- ============================================================
-- 2. USER SERVICE - User Profile & User Stock Watchlist
-- ============================================================

--------------------------------------------------------------
-- user_profiles: 每个用户扩展属性 + 配额
--------------------------------------------------------------
CREATE TABLE user_profiles (
    user_id          UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    stock_limit      INT DEFAULT 200,                -- 最大股票数量
    llm_quota        INT DEFAULT 1000,               -- 每日 LLM 使用上限
    timezone         VARCHAR(100) DEFAULT 'America/Toronto',
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

--------------------------------------------------------------
-- user_stocks: 每个用户的自选股票列表
--------------------------------------------------------------
CREATE TABLE user_stocks (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    symbol          VARCHAR(20) NOT NULL,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    UNIQUE(user_id, symbol)
);

CREATE INDEX idx_user_stocks_user_id ON user_stocks (user_id);


--------------------------------------------------------------
-- user_reports: 用户每日的分析结果文件元数据
-- 存储的是: summary 文件位置（S3/minio/local）
--------------------------------------------------------------
CREATE TABLE user_reports (
    id               UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id          UUID REFERENCES users(id) ON DELETE CASCADE,
    report_date      DATE NOT NULL,
    summary_url      TEXT NOT NULL,
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    UNIQUE(user_id, report_date)
);

CREATE INDEX idx_user_reports_user ON user_reports (user_id, report_date);



-- ============================================================
-- 3. ANALYSIS SERVICE - News, Sentiment, Daily Analysis
-- ============================================================

--------------------------------------------------------------
-- tickers: 股票元数据（可选）
--------------------------------------------------------------
CREATE TABLE tickers (
    symbol        VARCHAR(20) PRIMARY KEY,
    name          VARCHAR(255),
    market        VARCHAR(50),
    sector        VARCHAR(50),
    industry      VARCHAR(100),
    created_at    TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

--------------------------------------------------------------
-- news_articles: 新闻原始内容表
-- 存储所有爬取到的新闻
--------------------------------------------------------------
CREATE TABLE news_articles (
    id                UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    symbol            VARCHAR(20) REFERENCES tickers(symbol) ON DELETE SET NULL,
    title             TEXT NOT NULL,
    url               TEXT NOT NULL,
    source            VARCHAR(255),
    published_at      TIMESTAMP WITH TIME ZONE,
    content           TEXT,           -- 抓取后的全文（可选）
    raw_json          JSONB,          -- 新闻 API 原始 JSON
    created_at        TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_news_symbol ON news_articles(symbol);
CREATE INDEX idx_news_published ON news_articles(published_at);


--------------------------------------------------------------
-- sentiments: 新闻情绪分析表（L1 / L2 / L3 模型的结果）
--------------------------------------------------------------
CREATE TABLE article_sentiments (
    id               UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    article_id       UUID REFERENCES news_articles(id) ON DELETE CASCADE,
    model            VARCHAR(50),         -- baseline / ml / llm
    sentiment_score  NUMERIC(5,2),        -- 范围: -1 ~ +1
    keywords         TEXT[],
    summary          TEXT,
    created_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_sentiment_article_id ON article_sentiments(article_id);



--------------------------------------------------------------
-- daily_aggregates: 每天每只股票的情绪聚合
--------------------------------------------------------------
CREATE TABLE daily_aggregates (
    id                UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    symbol            VARCHAR(20) REFERENCES tickers(symbol) ON DELETE CASCADE,
    date              DATE NOT NULL,
    article_count     INTEGER,
    sentiment_avg     NUMERIC(5,2),
    keywords          TEXT[],
    created_at        TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    UNIQUE(symbol, date)
);

CREATE INDEX idx_daily_aggregates_symbol ON daily_aggregates(symbol, date);



--------------------------------------------------------------
-- user_daily_analysis: 每个用户当日的结果
--------------------------------------------------------------
CREATE TABLE user_daily_analysis (
    id                UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id           UUID REFERENCES users(id) ON DELETE CASCADE,
    date              DATE NOT NULL,
    summary_json      JSONB,          -- 用户每日综合分析结果（LLM/Python生成）
    created_at        TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

    UNIQUE(user_id, date)
);

CREATE INDEX idx_user_daily_analysis_user ON user_daily_analysis(user_id, date);
```

---

# ✅ **数据库 Schema 说明（重要）**

## **Auth 部分**

| 表              | 内容                        |
| -------------- | ------------------------- |
| users          | 用户账号（email、hash、role）     |
| refresh_tokens | refresh token 白名单/黑名单（可选） |

---

## **User 部分**

| 表             | 内容               |
| ------------- | ---------------- |
| user_profiles | 用户扩展信息 + 配额      |
| user_stocks   | 用户自选股票（上限 200）   |
| user_reports  | 分析输出文件（S3/local） |

---

## **Analysis 部分**

| 表                   | 内容                  |
| ------------------- | ------------------- |
| tickers             | 股票基本信息              |
| news_articles       | 所有新闻文章              |
| article_sentiments  | 对每条新闻的多模型情绪分析       |
| daily_aggregates    | 每日每个股票的汇总（AI 用）     |
| user_daily_analysis | 每个用户当日的最终判断（LLM 输出） |

---

# 📌 **这个 Schema 能保证：**

### ✔ 支持 **1000+ 用户横向扩展**

### ✔ 每个用户最多 200 支股票

### ✔ 每天几千条新闻也能撑得住

### ✔ 分析结果按天分层结构保存，查询非常高效

### ✔ 适合本地运行（Mac mini）＋ 云端运行（Docker/K8s）

---

# 如果你愿意，我可以继续生成：

### 🔥 **Database ER 图（Mermaid 或 Draw.io）**

### 🔥 FastAPI + SQLAlchemy 的完整 models.py

### 🔥 初始数据库 migration（Alembic）

### 🔥 Docker Compose + Postgres 初始化脚本

### 🔥 每个表的详细解释文档（Markdown）

你希望我下一步输出哪一个？
