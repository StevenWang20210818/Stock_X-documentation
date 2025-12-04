下面为你提供 **三个服务的 OpenAPI 草案（Auth / User / Analysis）**，全部以 **YAML（OpenAPI 3.1 Draft）** 格式编写，非常适合作为后续自动生成文档与联调的基础。
每个接口都包含 **示例请求（request）** 和 **示例响应（response）**。

你可以直接将这些内容保存为：

* `auth.openapi.yaml`
* `user.openapi.yaml`
* `analysis.openapi.yaml`

---

# ✅ **1. Auth Service — OpenAPI 草案** (`auth.openapi.yaml`)

```yaml
openapi: 3.1.0
info:
  title: Auth Service API
  version: 0.1.0

servers:
  - url: https://auth.example.com

paths:
  /auth/register:
    post:
      summary: User registration
      requestBody:
        required: true
        content:
          application/json:
            example:
              email: "user@example.com"
              password: "12345678"
      responses:
        "201":
          description: User created
          content:
            application/json:
              example:
                id: "9c7e5c62-4789-4c79-9a3b-daae3fd12e12"
                email: "user@example.com"

  /auth/login:
    post:
      summary: Login and get tokens
      requestBody:
        required: true
        content:
          application/json:
            example:
              email: "user@example.com"
              password: "12345678"
      responses:
        "200":
          description: OK
          content:
            application/json:
              example:
                access_token: "eyJhbGciOiJIUzI1NiIs..."
                refresh_token: "eyJhbGciOiJIUzI1NiIs..."
                token_type: "Bearer"

  /auth/refresh:
    post:
      summary: Refresh token
      requestBody:
        required: true
        content:
          application/json:
            example:
              refresh_token: "eyJhbGciOiJIUzI1NiIs..."
      responses:
        "200":
          description: New tokens
          content:
            application/json:
              example:
                access_token: "new_access_token..."
                refresh_token: "new_refresh_token..."
                token_type: "Bearer"

  /auth/logout:
    post:
      summary: Invalidate refresh token
      requestBody:
        required: true
        content:
          application/json:
            example:
              refresh_token: "eyJhbGciOiJIUzI1NiIs..."
      responses:
        "204":
          description: Logout success

  /auth/me:
    get:
      summary: Get current user profile
      security:
        - bearerAuth: []
      responses:
        "200":
          content:
            application/json:
              example:
                id: "9c7e5c62-4789-4c79-9a3b-daae3fd12e12"
                email: "user@example.com"
                role: "user"
```

---

# ✅ **2. User Service — OpenAPI 草案** (`user.openapi.yaml`)

```yaml
openapi: 3.1.0
info:
  title: User Service API
  version: 0.1.0

servers:
  - url: https://user.example.com

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer

paths:
  /user/stocks:
    get:
      summary: Get stock list of current user
      security:
        - bearerAuth: []
      responses:
        "200":
          content:
            application/json:
              example:
                stocks: ["AAPL", "MSFT", "GOOGL"]

    post:
      summary: Set or update user stock list
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            example:
              stocks: ["AAPL", "TSLA", "NVDA"]
      responses:
        "200":
          description: Updated
          content:
            application/json:
              example:
                message: "OK"
                count: 3

  /user/stocks/{symbol}:
    delete:
      summary: Remove single stock from list
      security:
        - bearerAuth: []
      parameters:
        - name: symbol
          in: path
          required: true
      responses:
        "200":
          content:
            application/json:
              example:
                message: "Removed TSLA"

  /user/reports:
    get:
      summary: Get report history of the user
      security:
        - bearerAuth: []
      parameters:
        - name: from
          in: query
          required: false
          example: "2025-01-01"
        - name: to
          in: query
          required: false
          example: "2025-01-31"
      responses:
        "200":
          content:
            application/json:
              example:
                reports:
                  - date: "2025-01-11"
                    tickers_count: 50
                    summary_url: "https://s3/reports/user1/2025-01-11.txt"
                  - date: "2025-01-10"
                    tickers_count: 50
                    summary_url: "https://s3/reports/user1/2025-01-10.txt"

  /user/profile:
    get:
      summary: Get extended user profile / quotas
      security:
        - bearerAuth: []
      responses:
        "200":
          content:
            application/json:
              example:
                id: "user-123"
                email: "abc@example.com"
                stock_limit: 200
                current_stock_count: 50
                llm_quota: 1000
```

---

# ✅ **3. Analysis Service — OpenAPI 草案** (`analysis.openapi.yaml`)

```yaml
openapi: 3.1.0
info:
  title: Analysis Service API
  version: 0.1.0

servers:
  - url: https://analysis.example.com

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer

paths:
  /analysis/ticker/{ticker}/latest:
    get:
      summary: Get latest aggregated data for a ticker
      security:
        - bearerAuth: []
      parameters:
        - name: ticker
          in: path
          required: true
      responses:
        "200":
          content:
            application/json:
              example:
                ticker: "AAPL"
                last_fetch: "2025-01-11T15:00:33Z"
                articles_count: 12
                sentiment_avg: 0.71
                keywords: ["revenue", "iPhone", "China"]
                latest_articles:
                  - id: "art-1"
                    title: "Apple sees strong holiday demand"
                    published_at: "2025-01-11T13:33:00Z"

  /analysis/run_now:
    post:
      summary: Trigger analysis immediately
      description: Used by admin or user to run tasks instantly
      security:
        - bearerAuth: []
      requestBody:
        content:
          application/json:
            example:
              user_id: "user-123"
              symbols: ["AAPL", "MSFT"]
      responses:
        "202":
          content:
            application/json:
              example:
                message: "Tasks queued"
                trace_id: "trace-abc-123"

  /analysis/user/{user_id}/daily:
    get:
      summary: Get daily report (analysis result) for user
      security:
        - bearerAuth: []
      parameters:
        - name: user_id
          in: path
          required: true
        - name: date
          in: query
          required: false
          example: "2025-01-11"
      responses:
        "200":
          content:
            application/json:
              example:
                user_id: "user-123"
                date: "2025-01-11"
                tickers: 50
                summary:
                  overall_sentiment: 0.68
                  sectors:
                    tech: 0.71
                    finance: 0.55
                highlights:
                  - ticker: "NVDA"
                    sentiment: 0.92
                    key_points:
                      - "AI demand soaring"
                      - "New GPU release"
                  - ticker: "AAPL"
                    sentiment: 0.65
                    key_points:
                      - "Strong iPhone sales"
                      - "Service revenue up"
```

---

# 如果你需要，我可以继续生成：

### ✔ 完整版 API 文档（全部路径 + JSON Schema）

### ✔ 每个服务自动化生成 Swagger UI 的代码

### ✔ 每个服务的目录结构模板（Node / FastAPI）

### ✔ Docker Compose（本地开发环境）

### ✔ Microservices 架构的数据库 schema + migration 文件

只要告诉我：
**下一步你希望我生成什么？**
