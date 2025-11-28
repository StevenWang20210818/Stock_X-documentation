# Design Document - Analysis Service

## Overview

The Analysis Service is a Python microservice built with FastAPI that orchestrates stock market data analysis. It manages task queuing to Celery workers, aggregates analysis results, provides query interfaces for analyzed data, and handles scheduled periodic tasks. The service acts as the coordination layer between user requests and background processing workers.

## Architecture

### Technology Stack

- **Runtime**: Python 3.11+
- **Framework**: FastAPI 0.104+
- **Task Queue**: Celery 5.3+ with RabbitMQ broker
- **Database**: PostgreSQL 15 (via SQLAlchemy 2.0+)
- **Cache**: Redis 7 (via redis-py)
- **Vector DB**: ChromaDB (via chromadb client)
- **Validation**: Pydantic 2.0+
- **Testing**: pytest, httpx
- **Logging**: structlog

### Service Structure

```
analysis-service/
├── app/
│   ├── main.py
│   ├── config.py
│   ├── api/
│   │   ├── v1/
│   │   │   ├── analysis.py
│   │   │   ├── tasks.py
│   │   │   ├── articles.py
│   │   │   └── health.py
│   ├── services/
│   │   ├── analysis_service.py
│   │   ├── task_service.py
│   │   ├── aggregation_service.py
│   │   └── vector_service.py
│   ├── repositories/
│   │   ├── article_repository.py
│   │   ├── sentiment_repository.py
│   │   └── aggregate_repository.py
│   ├── models/
│   │   ├── database.py
│   │   ├── schemas.py
│   │   └── enums.py
│   ├── celery_app.py
│   ├── dependencies.py
│   └── utils/
│       ├── errors.py
│       ├── logger.py
│       └── cache.py
├── tests/
├── Dockerfile
├── requirements.txt
└── pyproject.toml
```

## API Endpoints

### POST /analysis/trigger
```python
Request:
{
    "symbols": ["AAPL", "TSLA"],  # Optional, defaults to user's portfolio
    "force": false  # Force refresh even if recent data exists
}

Response (202):
{
    "task_ids": ["uuid1", "uuid2"],
    "symbols": ["AAPL", "TSLA"],
    "estimated_completion": "2025-01-15T10:35:00Z",
    "status_url": "/analysis/tasks/status"
}
```

### GET /analysis/stock/{symbol}
```python
Response (200):
{
    "symbol": "AAPL",
    "last_updated": "2025-01-15T10:30:00Z",
    "article_count": 25,
    "sentiment": {
        "average": 0.65,
        "median": 0.70,
        "std_dev": 0.15
    },
    "recent_articles": [
        {
            "id": "uuid",
            "title": "Apple announces...",
            "published_at": "2025-01-15T09:00:00Z",
            "sentiment_score": 0.85,
            "source": "Reuters"
        }
    ],
    "keywords": ["revenue", "iPhone", "China"]
}
```

### GET /analysis/user/{user_id}
```python
Query Parameters:
- date: str (ISO date, default: today)
- include_articles: bool (default: false)

Response (200):
{
    "user_id": "uuid",
    "date": "2025-01-15",
    "portfolio_count": 50,
    "overall_sentiment": 0.68,
    "sector_breakdown": {
        "technology": 0.72,
        "finance": 0.55,
        "healthcare": 0.61
    },
    "highlights": [
        {
            "symbol": "NVDA",
            "sentiment": 0.92,
            "key_points": ["AI demand soaring", "New GPU release"]
        }
    ],
    "generated_at": "2025-01-15T10:30:00Z"
}
```

### GET /analysis/tasks/status
```python
Query Parameters:
- task_ids: str (comma-separated)

Response (200):
{
    "tasks": [
        {
            "task_id": "uuid",
            "status": "SUCCESS",
            "progress": 100,
            "result": {"articles_fetched": 15},
            "started_at": "2025-01-15T10:30:00Z",
            "completed_at": "2025-01-15T10:30:45Z"
        }
    ]
}
```

### GET /analysis/queue/status
```python
Response (200):
{
    "pending": 45,
    "active": 8,
    "failed": 2,
    "workers": {
        "total": 4,
        "active": 4,
        "idle": 0
    },
    "avg_processing_time_seconds": 12.5,
    "queue_health": "healthy"
}
```

### GET /analysis/articles
```python
Query Parameters:
- symbols: str (comma-separated)
- from_date: str (ISO date)
- to_date: str (ISO date)
- min_sentiment: float
- max_sentiment: float
- limit: int (default: 20)
- offset: int (default: 0)

Response (200):
{
    "articles": [...],
    "total": 150,
    "limit": 20,
    "offset": 0
}
```

### POST /analysis/search
```python
Request:
{
    "query": "Apple supply chain issues",
    "symbols": ["AAPL"],  # Optional filter
    "limit": 10
}

Response (200):
{
    "results": [
        {
            "article": {...},
            "similarity_score": 0.89
        }
    ],
    "query_time_ms": 245
}
```

## Data Models

### Database Models (SQLAlchemy)

```python
class Article(Base):
    __tablename__ = "articles"
    
    id: Mapped[UUID] = mapped_column(primary_key=True)
    symbol: Mapped[str] = mapped_column(String(20), index=True)
    title: Mapped[str] = mapped_column(Text)
    url: Mapped[str] = mapped_column(Text, unique=True)
    source: Mapped[str] = mapped_column(String(255))
    published_at: Mapped[datetime] = mapped_column(index=True)
    content: Mapped[str] = mapped_column(Text, nullable=True)
    content_hash: Mapped[str] = mapped_column(String(64), unique=True)
    raw_data: Mapped[dict] = mapped_column(JSON)
    created_at: Mapped[datetime] = mapped_column(default=func.now())

class ArticleSentiment(Base):
    __tablename__ = "article_sentiments"
    
    id: Mapped[UUID] = mapped_column(primary_key=True)
    article_id: Mapped[UUID] = mapped_column(ForeignKey("articles.id"))
    model: Mapped[str] = mapped_column(String(50))
    sentiment_score: Mapped[float] = mapped_column(Numeric(5, 2))
    confidence: Mapped[float] = mapped_column(Numeric(5, 2))
    keywords: Mapped[list[str]] = mapped_column(ARRAY(String))
    summary: Mapped[str] = mapped_column(Text, nullable=True)
    created_at: Mapped[datetime] = mapped_column(default=func.now())

class DailyAggregate(Base):
    __tablename__ = "daily_aggregates"
    
    id: Mapped[UUID] = mapped_column(primary_key=True)
    symbol: Mapped[str] = mapped_column(String(20), index=True)
    date: Mapped[date] = mapped_column(index=True)
    article_count: Mapped[int]
    sentiment_avg: Mapped[float] = mapped_column(Numeric(5, 2))
    sentiment_std: Mapped[float] = mapped_column(Numeric(5, 2))
    keywords: Mapped[list[str]] = mapped_column(ARRAY(String))
    metadata: Mapped[dict] = mapped_column(JSON)
    created_at: Mapped[datetime] = mapped_column(default=func.now())
    
    __table_args__ = (UniqueConstraint('symbol', 'date'),)
```

### Pydantic Schemas

```python
class TriggerAnalysisRequest(BaseModel):
    symbols: list[str] | None = None
    force: bool = False

class TriggerAnalysisResponse(BaseModel):
    task_ids: list[str]
    symbols: list[str]
    estimated_completion: datetime
    status_url: str

class StockDataResponse(BaseModel):
    symbol: str
    last_updated: datetime
    article_count: int
    sentiment: SentimentStats
    recent_articles: list[ArticleSummary]
    keywords: list[str]

class SentimentStats(BaseModel):
    average: float
    median: float
    std_dev: float

class TaskStatus(BaseModel):
    task_id: str
    status: str  # PENDING, RUNNING, SUCCESS, FAILURE
    progress: int | None = None
    result: dict | None = None
    error: str | None = None
    started_at: datetime | None = None
    completed_at: datetime | None = None
```

## Core Services

### AnalysisService

```python
class AnalysisService:
    def __init__(self, db: Session, cache: Redis, celery_app: Celery):
        self.db = db
        self.cache = cache
        self.celery = celery_app
    
    async def trigger_analysis(
        self, 
        user_id: str, 
        symbols: list[str] | None = None,
        force: bool = False
    ) -> TriggerAnalysisResponse:
        """Trigger analysis tasks for user's stocks"""
        # Get user's portfolio if symbols not provided
        if not symbols:
            symbols = await self.get_user_symbols(user_id)
        
        # Deduplicate symbols
        symbols = list(set(symbols))
        
        # Check if recent data exists (unless force=True)
        if not force:
            symbols = await self.filter_stale_symbols(symbols)
        
        # Enqueue tasks
        task_ids = []
        for symbol in symbols:
            task = fetch_news_task.delay(symbol, datetime.utcnow())
            task_ids.append(task.id)
        
        return TriggerAnalysisResponse(
            task_ids=task_ids,
            symbols=symbols,
            estimated_completion=datetime.utcnow() + timedelta(minutes=5),
            status_url="/analysis/tasks/status"
        )
    
    async def get_stock_data(self, symbol: str) -> StockDataResponse:
        """Get latest analysis data for a stock"""
        # Check cache
        cache_key = f"stock_data:{symbol}"
        cached = await self.cache.get(cache_key)
        if cached:
            return StockDataResponse.parse_raw(cached)
        
        # Query database
        articles = await self.article_repo.get_recent_articles(symbol, limit=25)
        sentiments = await self.sentiment_repo.get_by_articles([a.id for a in articles])
        aggregate = await self.aggregate_repo.get_latest(symbol)
        
        # Build response
        response = StockDataResponse(
            symbol=symbol,
            last_updated=aggregate.created_at if aggregate else None,
            article_count=len(articles),
            sentiment=self.calculate_sentiment_stats(sentiments),
            recent_articles=[self.to_article_summary(a) for a in articles[:10]],
            keywords=aggregate.keywords if aggregate else []
        )
        
        # Cache for 1 hour
        await self.cache.setex(cache_key, 3600, response.json())
        
        return response
```

### TaskService

```python
class TaskService:
    def __init__(self, celery_app: Celery):
        self.celery = celery_app
    
    async def get_task_status(self, task_ids: list[str]) -> list[TaskStatus]:
        """Get status of multiple tasks"""
        statuses = []
        for task_id in task_ids:
            result = AsyncResult(task_id, app=self.celery)
            statuses.append(TaskStatus(
                task_id=task_id,
                status=result.status,
                progress=result.info.get('progress') if isinstance(result.info, dict) else None,
                result=result.result if result.successful() else None,
                error=str(result.info) if result.failed() else None
            ))
        return statuses
    
    async def get_queue_status(self) -> dict:
        """Get queue health metrics"""
        inspect = self.celery.control.inspect()
        
        # Get active tasks
        active = inspect.active()
        active_count = sum(len(tasks) for tasks in (active or {}).values())
        
        # Get reserved tasks
        reserved = inspect.reserved()
        reserved_count = sum(len(tasks) for tasks in (reserved or {}).values())
        
        # Get worker stats
        stats = inspect.stats()
        worker_count = len(stats or {})
        
        return {
            "pending": reserved_count,
            "active": active_count,
            "workers": {
                "total": worker_count,
                "active": worker_count,
                "idle": 0 if active_count > 0 else worker_count
            },
            "queue_health": "healthy" if reserved_count < 1000 else "warning"
        }
```

### VectorService

```python
class VectorService:
    def __init__(self, chroma_client: chromadb.Client):
        self.client = chroma_client
    
    async def search_similar(
        self, 
        query: str, 
        symbols: list[str] | None = None,
        limit: int = 10
    ) -> list[dict]:
        """Search for similar articles using vector similarity"""
        # Generate query embedding
        embedding = await self.generate_embedding(query)
        
        # Get collection
        collection = self.client.get_collection("articles")
        
        # Build filter
        where = {"symbol": {"$in": symbols}} if symbols else None
        
        # Query
        results = collection.query(
            query_embeddings=[embedding],
            n_results=limit,
            where=where
        )
        
        # Format results
        return [
            {
                "article_id": results["ids"][0][i],
                "similarity_score": 1 - results["distances"][0][i],
                "metadata": results["metadatas"][0][i]
            }
            for i in range(len(results["ids"][0]))
        ]
```

## Celery Configuration

```python
# celery_app.py
from celery import Celery

celery_app = Celery(
    "analysis-service",
    broker=os.getenv("RABBITMQ_URL"),
    backend=os.getenv("REDIS_URL")
)

celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    task_track_started=True,
    task_time_limit=300,  # 5 minutes
    task_soft_time_limit=240,  # 4 minutes
    worker_prefetch_multiplier=1,
    worker_max_tasks_per_child=1000
)
```

## Caching Strategy

```python
# Cache keys and TTLs
CACHE_KEYS = {
    "stock_data": ("stock_data:{symbol}", 3600),  # 1 hour
    "user_analysis": ("user_analysis:{user_id}:{date}", 1800),  # 30 minutes
    "article_list": ("articles:{symbol}:{date}", 1800),  # 30 minutes
    "queue_status": ("queue_status", 60)  # 1 minute
}

async def get_cached_or_compute(
    cache_key: str,
    ttl: int,
    compute_fn: Callable
) -> Any:
    """Generic cache-aside pattern"""
    cached = await redis.get(cache_key)
    if cached:
        return json.loads(cached)
    
    result = await compute_fn()
    await redis.setex(cache_key, ttl, json.dumps(result))
    return result
```

## Error Handling

```python
class AnalysisError(Exception):
    """Base exception for analysis service"""
    pass

class TaskQueueFullError(AnalysisError):
    """Queue is at capacity"""
    pass

class DataNotFoundError(AnalysisError):
    """Requested data does not exist"""
    pass

@app.exception_handler(AnalysisError)
async def analysis_error_handler(request: Request, exc: AnalysisError):
    return JSONResponse(
        status_code=400,
        content={
            "error": {
                "code": exc.__class__.__name__,
                "message": str(exc),
                "trace_id": request.state.trace_id
            }
        }
    )
```

## Testing Strategy

```python
# tests/test_analysis_service.py
@pytest.mark.asyncio
async def test_trigger_analysis():
    """Test triggering analysis for user stocks"""
    response = await client.post(
        "/analysis/trigger",
        json={"symbols": ["AAPL", "TSLA"]},
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 202
    assert len(response.json()["task_ids"]) == 2

@pytest.mark.asyncio
async def test_get_stock_data():
    """Test retrieving stock analysis data"""
    response = await client.get(
        "/analysis/stock/AAPL",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 200
    assert response.json()["symbol"] == "AAPL"
```

## Deployment

### Environment Variables

```bash
DATABASE_URL=postgresql://user:pass@postgres:5432/stockdb
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672//
REDIS_URL=redis://redis:6379/0
CHROMA_HOST=chroma:8000
JWT_SECRET=shared-secret
LOG_LEVEL=INFO
```

### Health Checks

```python
@app.get("/health")
async def health_check():
    """Kubernetes health check"""
    checks = {
        "database": await check_database(),
        "rabbitmq": await check_rabbitmq(),
        "redis": await check_redis(),
        "chroma": await check_chroma()
    }
    
    status = "healthy" if all(checks.values()) else "degraded"
    
    return {
        "status": status,
        "timestamp": datetime.utcnow().isoformat(),
        "dependencies": checks
    }
```
