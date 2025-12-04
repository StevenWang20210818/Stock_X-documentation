下面给你一个 **“Celery + RabbitMQ 工作流示例（Analysis 微服务版本）”**，与你前面所有的微服务架构完全兼容。
这是一个可直接运行的 **生产级 Celery 工作流结构**（带 FastAPI、RabbitMQ、定时任务、任务结果回调、分布式 Worker）。

---

# 🐇 Celery + RabbitMQ 工作流示例

（适用于你的股票抓取 + 分析微服务）

---

# 📌 架构示意

你的 Analysis 微服务体系结构将类似这样：

```
FastAPI API → RabbitMQ (Broker) → Celery Workers → PostgreSQL
                           ↑
                        Redis (可选：缓存 + Backend)
```

---

# 🗂 目录结构（analysis-service）

```
analysis-service/
 └── app/
      ├── main.py                 # FastAPI
      ├── celery_app.py           # Celery 初始化
      ├── tasks/
      │     ├── fetch.py          # 抓取任务
      │     ├── analyze.py        # 分析任务
      │     └── pipeline.py       # 工作流串联
      ├── worker.py               # Celery worker 启动入口
      ├── database.py
      ├── models.py
      └── requirements.txt
```

---

# 1️⃣ celery_app.py - Celery 初始化

```python
from celery import Celery
import os

BROKER_URL = os.getenv("RABBITMQ_URL", "amqp://guest:guest@rabbitmq:5672//")
BACKEND_URL = os.getenv("REDIS_URL", "redis://redis:6379/0")

celery_app = Celery(
    "analysis-service",
    broker=BROKER_URL,
    backend=BACKEND_URL,
)

# 自动发现 tasks/ 目录中的任务
celery_app.autodiscover_tasks(["app.tasks"])
```

---

# 2️⃣ 任务示例 - fetch.py（抓取股票数据）

```python
from app.celery_app import celery_app
import httpx

@celery_app.task(name="fetch_stock")
def fetch_stock(stock_symbol: str) -> dict:
    """
    用于抓取某支股票的新闻/行情
    """
    url = f"https://example.com/stock_api?symbol={stock_symbol}"
    r = httpx.get(url)
    
    print(f"[Fetch] {stock_symbol} 已抓取")

    return {"symbol": stock_symbol, "raw": r.json()}
```

---

# 3️⃣ 任务示例 - analyze.py（分析数据）

```python
from app.celery_app import celery_app

@celery_app.task(name="analyze_stock")
def analyze_stock(data: dict):
    symbol = data["symbol"]
    raw = data["raw"]

    # 假设做一个情绪分析
    score = 0
    for msg in raw.get("news", []):
        score += 1 if "good" in msg["title"].lower() else -1

    print(f"[Analyze] {symbol} 情绪分数: {score}")

    return {
        "symbol": symbol,
        "sentiment_score": score,
        "raw": raw,
    }
```

---

# 4️⃣ 多任务串联（工作流 Pipeline）

你可以把两个任务串联成一个 **workflow**。

## pipeline.py

```python
from app.celery_app import celery_app
from celery import chain
from app.tasks.fetch import fetch_stock
from app.tasks.analyze import analyze_stock

@celery_app.task(name="run_pipeline")
def run_pipeline(stock_symbol: str):
    """
    抓取 → 分析 的完整工作流
    """
    workflow = chain(
        fetch_stock.s(stock_symbol),
        analyze_stock.s()
    )
    result = workflow.delay()
    return {"task_id": result.id}
```

---

# 5️⃣ FastAPI 调用 Celery 管道任务（main.py）

```python
from fastapi import FastAPI
from app.tasks.pipeline import run_pipeline

app = FastAPI()

@app.get("/analysis/run/{symbol}")
def run_analysis(symbol: str):
    """
    提交 Celery 工作流
    """
    task = run_pipeline.delay(symbol)
    return {"task_id": task.id, "status": "queued"}
```

---

# 6️⃣ Worker 启动入口（worker.py）

```python
from app.celery_app import celery_app

if __name__ == "__main__":
    celery_app.worker_main()
```

---

# 7️⃣ docker-compose（加入 RabbitMQ + Worker）

在原来的 compose 基础上新增：

```yaml
  rabbitmq:
    image: rabbitmq:3-management
    container_name: rabbitmq
    ports:
      - "5672:5672"   # AMQP
      - "15672:15672" # Web UI: http://localhost:15672
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
```

并让 Celery worker 用 RabbitMQ：

```yaml
worker:
  build: ./analysis-service
  command: ["celery", "-A", "app.worker", "worker", "--loglevel=INFO"]
  environment:
    RABBITMQ_URL: "amqp://guest:guest@rabbitmq:5672//"
    REDIS_URL: "redis://redis:6379/0"
```

---

# 🔬 如何测试工作流

### 1. 启动所有服务

```bash
docker compose up --build
```

### 2. 调用 API 提交任务

```bash
curl http://localhost/analysis/run/AAPL
```

输出：

```json
{
  "task_id": "adfe32fa9...",
  "status": "queued"
}
```

### 3. 查看 RabbitMQ 队列

浏览器打开：

```
http://localhost:15672
user: guest
pass: guest
```

你会看到：

* `celery` 队列
* 正在执行的 worker 状态

---

# ✨ 这个工作流适合你的原因

* 可以 **并发抓取 20/50/100/200 支股票**
* 每个用户都可以有自己的任务队列
* 可以横向扩展（加机器 → 加 Worker）
* RabbitMQ 支持高吞吐量，适合你未来会有“几百用户 × 200 股票”的场景
* Celery chain + chord 可以做更复杂的管道（例如 NLP + LLM）

---

# 📌 想继续吗？我可以为你生成：

### 下一步可选：

1. **更高级的 Celery 工作流（chord：200 股票全部完成 → 汇总分析）**
2. **LLM 分析任务集成（OpenAI / Anthropic）**
3. **为每个用户建立独立任务队列（RabbitMQ routing key）**
4. **Analysis Service 完整代码模板**
5. **本地测试脚本 + 单元测试**

你想继续哪一步？
