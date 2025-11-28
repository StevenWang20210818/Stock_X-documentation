# Design Document - Worker Service

## Overview

The Worker Service is a Python-based Celery worker pool that executes background tasks for data fetching, processing, and analysis. It integrates with external APIs, databases, vector stores, and LLM services to provide comprehensive stock market analysis. The service is designed for horizontal scalability, fault tolerance, and efficient resource utilization.

## Architecture

### Technology Stack

- **Runtime**: Python 3.11+
- **Task Queue**: Celery 5.3+
- **Message Broker**: RabbitMQ (via kombu)
- **Result Backend**: Redis (via redis-py)
- **Database**: PostgreSQL (via SQLAlchemy)
- **Vector DB**: ChromaDB (via chromadb client)
- **HTTP Client**: httpx (async)
- **LLM**: OpenAI SDK, Anthropic SDK
- **Logging**: structlog
- **Testing**: pytest

### Service Structure

```
worker-service/
├── app/
│   ├── celery_app.py
│   ├── config.py
│   ├── tasks/
│   │   ├── fetch_tasks.py
│   │   ├── embedding_tasks.py
│   │   ├── sentiment_tasks.py
│   │   ├── aggregation_tasks.py
│   │   └── report_tasks.py
│   ├── services/
│   │   ├── news_fetcher.py
│   │   ├── embedding_service.py
│   │   ├── sentiment_analyzer.py
│   │   ├── llm_service.py
│   │   └── vector_store.py
│   ├── repositories/
│   │   ├── article_repository.py
│   │   ├── sentiment_repository.py
│   │   └── aggregate_repository.py
│   ├── models/
│   │   └── database.py
│   ├── utils/
│   │   ├── deduplication.py
│   │   ├── retry.py
│   │   ├── circuit_breaker.py
│   │   └── logger.py
│   └── integrations/
│       ├── newsapi.py
│       ├── alphavantage.py
│       └── openai_client.py
├── tests/
├── Dockerfile
└── requirements.txt
```

## Celery Configuration

```python
# celery_app.py
from celery import Celery
from kombu import Exchange, Queue

celery_app = Celery(
    "worker-service",
    broker=os.getenv("RABBITMQ_URL"),
    backend=os.getenv("REDIS_URL")
)

# Task routing
celery_app.conf.task_routes = {
    "app.tasks.fetch_tasks.*": {"queue": "fetch"},
    "app.tasks.embedding_tasks.*": {"queue": "embedding"},
    "app.tasks.sentiment_tasks.*": {"queue": "sentiment"},
    "app.tasks.aggregation_tasks.*": {"queue": "aggregation"},
    "app.tasks.report_tasks.*": {"queue": "reports"}
}

# Worker configuration
celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    
    # Task execution
    task_track_started=True,
    task_time_limit=300,  # 5 minutes hard limit
    task_soft_time_limit=240,  # 4 minutes soft limit
    task_acks_late=True,  # Acknowledge after task completion
    task_reject_on_worker_lost=True,
    
    # Retry configuration
    task_autoretry_for=(Exception,),
    task_retry_kwargs={"max_retries": 3},
    task_retry_backoff=True,
    task_retry_backoff_max=600,  # 10 minutes max
    task_retry_jitter=True,
    
    # Worker configuration
    worker_prefetch_multiplier=1,  # Fetch one task at a time
    worker_max_tasks_per_child=1000,  # Restart worker after 1000 tasks
    worker_disable_rate_limits=False,
    
    # Result backend
    result_expires=3600,  # Results expire after 1 hour
    result_backend_transport_options={
        "master_name": "mymaster",
        "retry_on_timeout": True
    }
)
```

## Task Definitions

### Fetch News Task

```python
# tasks/fetch_tasks.py
from celery import Task
from app.celery_app import celery_app
from app.services.news_fetcher import NewsFetcher
from app.utils.deduplication import ContentDeduplicator

class FetchNewsTask(Task):
    """Base task with retry logic and error handling"""
    autoretry_for = (ConnectionError, TimeoutError)
    retry_kwargs = {"max_retries": 3}
    retry_backoff = True

@celery_app.task(
    base=FetchNewsTask,
    bind=True,
    name="fetch_news"
)
def fetch_news_task(self, symbol: str, since: str) -> dict:
    """
    Fetch news articles for a stock symbol
    
    Args:
        symbol: Stock ticker symbol
        since: ISO datetime string for articles published after this time
    
    Returns:
        dict: {
            "symbol": str,
            "articles_fetched": int,
            "articles_stored": int,
            "duplicates_skipped": int
        }
    """
    try:
        # Update task state
        self.update_state(
            state="RUNNING",
            meta={"progress": 0, "status": "Fetching articles"}
        )
        
        # Initialize services
        fetcher = NewsFetcher()
        deduplicator = ContentDeduplicator()
        
        # Fetch articles from external API
        articles = fetcher.fetch_articles(symbol, since)
        self.update_state(
            state="RUNNING",
            meta={"progress": 50, "status": "Processing articles"}
        )
        
        # Deduplicate and store
        stored_count = 0
        duplicate_count = 0
        
        for article in articles:
            if not deduplicator.is_duplicate(article):
                article_repo.create(article)
                stored_count += 1
                
                # Enqueue embedding task
                embed_article_task.delay(article["id"])
            else:
                duplicate_count += 1
        
        self.update_state(
            state="RUNNING",
            meta={"progress": 100, "status": "Complete"}
        )
        
        return {
            "symbol": symbol,
            "articles_fetched": len(articles),
            "articles_stored": stored_count,
            "duplicates_skipped": duplicate_count
        }
        
    except Exception as exc:
        # Log error with context
        logger.error(
            "fetch_news_failed",
            symbol=symbol,
            error=str(exc),
            task_id=self.request.id
        )
        raise self.retry(exc=exc, countdown=60)
```

### Embedding Generation Task

```python
# tasks/embedding_tasks.py
@celery_app.task(
    bind=True,
    name="embed_article",
    autoretry_for=(ConnectionError,),
    retry_kwargs={"max_retries": 3}
)
def embed_article_task(self, article_id: str) -> dict:
    """
    Generate embedding for an article
    
    Args:
        article_id: UUID of article
    
    Returns:
        dict: {
            "article_id": str,
            "embedding_model": str,
            "vector_id": str
        }
    """
    try:
        # Retrieve article
        article = article_repo.get_by_id(article_id)
        if not article:
            raise ValueError(f"Article {article_id} not found")
        
        # Generate embedding
        embedding_service = EmbeddingService()
        text = f"{article.title}\n{article.content}"
        embedding = embedding_service.generate(text)
        
        # Store in vector database
        vector_store = VectorStore()
        vector_id = vector_store.store(
            embedding=embedding,
            metadata={
                "article_id": article_id,
                "symbol": article.symbol,
                "published_at": article.published_at.isoformat()
            }
        )
        
        # Update article metadata
        article_repo.update_embedding_status(article_id, vector_id)
        
        # Enqueue sentiment analysis
        analyze_sentiment_task.delay(article_id)
        
        return {
            "article_id": article_id,
            "embedding_model": embedding_service.model_name,
            "vector_id": vector_id
        }
        
    except Exception as exc:
        logger.error(
            "embed_article_failed",
            article_id=article_id,
            error=str(exc)
        )
        raise self.retry(exc=exc)
```

### Sentiment Analysis Task

```python
# tasks/sentiment_tasks.py
@celery_app.task(
    bind=True,
    name="analyze_sentiment",
    autoretry_for=(ConnectionError,),
    retry_kwargs={"max_retries": 3}
)
def analyze_sentiment_task(self, article_id: str, use_llm: bool = False) -> dict:
    """
    Analyze sentiment of an article
    
    Args:
        article_id: UUID of article
        use_llm: Whether to use LLM for analysis
    
    Returns:
        dict: {
            "article_id": str,
            "sentiment_score": float,
            "confidence": float,
            "model": str
        }
    """
    try:
        # Retrieve article
        article = article_repo.get_by_id(article_id)
        
        # Choose analyzer
        if use_llm:
            analyzer = LLMSentimentAnalyzer()
            model = "llm"
        else:
            analyzer = RuleBasedSentimentAnalyzer()
            model = "baseline"
        
        # Analyze sentiment
        result = analyzer.analyze(article.content)
        
        # Store sentiment
        sentiment_repo.create({
            "article_id": article_id,
            "model": model,
            "sentiment_score": result["score"],
            "confidence": result["confidence"],
            "keywords": result.get("keywords", []),
            "summary": result.get("summary")
        })
        
        return {
            "article_id": article_id,
            "sentiment_score": result["score"],
            "confidence": result["confidence"],
            "model": model
        }
        
    except Exception as exc:
        logger.error(
            "analyze_sentiment_failed",
            article_id=article_id,
            error=str(exc)
        )
        # Fall back to neutral score
        sentiment_repo.create({
            "article_id": article_id,
            "model": "fallback",
            "sentiment_score": 0.0,
            "confidence": 0.0
        })
        raise self.retry(exc=exc)
```

### Daily Aggregation Task

```python
# tasks/aggregation_tasks.py
@celery_app.task(
    bind=True,
    name="aggregate_daily_data",
    autoretry_for=(Exception,),
    retry_kwargs={"max_retries": 2}
)
def aggregate_daily_data_task(self, symbol: str, date: str) -> dict:
    """
    Aggregate daily data for a stock symbol
    
    Args:
        symbol: Stock ticker
        date: ISO date string
    
    Returns:
        dict: Aggregation statistics
    """
    try:
        # Get all articles for symbol and date
        articles = article_repo.get_by_symbol_and_date(symbol, date)
        
        if len(articles) < 3:
            logger.info(
                "insufficient_data_for_aggregation",
                symbol=symbol,
                date=date,
                article_count=len(articles)
            )
            return {"skipped": True, "reason": "insufficient_data"}
        
        # Get sentiments
        article_ids = [a.id for a in articles]
        sentiments = sentiment_repo.get_by_articles(article_ids)
        
        # Calculate statistics
        scores = [s.sentiment_score for s in sentiments]
        avg_sentiment = statistics.mean(scores)
        median_sentiment = statistics.median(scores)
        std_sentiment = statistics.stdev(scores) if len(scores) > 1 else 0.0
        
        # Extract keywords
        all_keywords = []
        for s in sentiments:
            all_keywords.extend(s.keywords or [])
        top_keywords = Counter(all_keywords).most_common(10)
        
        # Store aggregate
        aggregate_repo.upsert({
            "symbol": symbol,
            "date": date,
            "article_count": len(articles),
            "sentiment_avg": avg_sentiment,
            "sentiment_std": std_sentiment,
            "keywords": [k[0] for k in top_keywords]
        })
        
        return {
            "symbol": symbol,
            "date": date,
            "article_count": len(articles),
            "sentiment_avg": avg_sentiment
        }
        
    except Exception as exc:
        logger.error(
            "aggregate_daily_data_failed",
            symbol=symbol,
            date=date,
            error=str(exc)
        )
        raise self.retry(exc=exc)
```

### User Report Generation Task

```python
# tasks/report_tasks.py
@celery_app.task(
    bind=True,
    name="generate_user_report",
    autoretry_for=(Exception,),
    retry_kwargs={"max_retries": 2}
)
def generate_user_report_task(self, user_id: str, date: str) -> dict:
    """
    Generate personalized report for a user
    
    Args:
        user_id: User UUID
        date: ISO date string
    
    Returns:
        dict: Report metadata
    """
    try:
        # Get user's portfolio
        portfolio = portfolio_repo.get_by_user(user_id)
        symbols = [s.symbol for s in portfolio]
        
        if not symbols:
            return {"skipped": True, "reason": "empty_portfolio"}
        
        # Get aggregates for all symbols
        aggregates = aggregate_repo.get_by_symbols_and_date(symbols, date)
        
        # Calculate overall statistics
        overall_sentiment = statistics.mean([a.sentiment_avg for a in aggregates])
        
        # Group by sector (if available)
        sector_breakdown = {}
        for agg in aggregates:
            ticker = ticker_repo.get_by_symbol(agg.symbol)
            sector = ticker.sector if ticker else "Unknown"
            if sector not in sector_breakdown:
                sector_breakdown[sector] = []
            sector_breakdown[sector].append(agg.sentiment_avg)
        
        sector_sentiments = {
            sector: statistics.mean(scores)
            for sector, scores in sector_breakdown.items()
        }
        
        # Identify highlights (top 5 positive, top 5 negative)
        sorted_aggs = sorted(aggregates, key=lambda a: a.sentiment_avg, reverse=True)
        highlights = [
            {
                "symbol": agg.symbol,
                "sentiment": float(agg.sentiment_avg),
                "key_points": agg.keywords[:3]
            }
            for agg in sorted_aggs[:5] + sorted_aggs[-5:]
        ]
        
        # Generate LLM summary if quota available
        summary_text = None
        user_profile = user_repo.get_profile(user_id)
        if user_profile.llm_used < user_profile.llm_quota:
            llm_service = LLMService()
            summary_text = llm_service.generate_summary(aggregates)
            user_repo.increment_llm_usage(user_id, 1)
        
        # Store report
        report = report_repo.create({
            "user_id": user_id,
            "report_date": date,
            "stock_count": len(symbols),
            "summary_text": summary_text,
            "summary_json": {
                "overall_sentiment": overall_sentiment,
                "sector_breakdown": sector_sentiments,
                "highlights": highlights
            }
        })
        
        return {
            "user_id": user_id,
            "date": date,
            "report_id": report.id,
            "stock_count": len(symbols)
        }
        
    except Exception as exc:
        logger.error(
            "generate_user_report_failed",
            user_id=user_id,
            date=date,
            error=str(exc)
        )
        raise self.retry(exc=exc)
```

## Service Implementations

### News Fetcher

```python
# services/news_fetcher.py
class NewsFetcher:
    """Fetch news from multiple sources"""
    
    def __init__(self):
        self.sources = [
            NewsAPIClient(),
            AlphaVantageClient(),
            # Add more sources
        ]
        self.circuit_breaker = CircuitBreaker(
            failure_threshold=5,
            recovery_timeout=300
        )
    
    def fetch_articles(self, symbol: str, since: datetime) -> list[dict]:
        """Fetch articles from all sources"""
        all_articles = []
        
        for source in self.sources:
            try:
                if self.circuit_breaker.is_open(source.name):
                    logger.warning(f"Circuit breaker open for {source.name}")
                    continue
                
                articles = source.fetch(symbol, since)
                all_articles.extend(articles)
                self.circuit_breaker.record_success(source.name)
                
            except Exception as exc:
                logger.error(
                    "source_fetch_failed",
                    source=source.name,
                    symbol=symbol,
                    error=str(exc)
                )
                self.circuit_breaker.record_failure(source.name)
        
        return all_articles
```

### Embedding Service

```python
# services/embedding_service.py
class EmbeddingService:
    """Generate embeddings using configured model"""
    
    def __init__(self):
        self.model_name = os.getenv("EMBEDDING_MODEL", "text-embedding-3-large")
        self.client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
    
    def generate(self, text: str) -> list[float]:
        """Generate embedding for text"""
        response = self.client.embeddings.create(
            model=self.model_name,
            input=text
        )
        return response.data[0].embedding
```

### LLM Service

```python
# services/llm_service.py
class LLMService:
    """LLM integration for advanced analysis"""
    
    def __init__(self):
        self.client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
        self.model = os.getenv("LLM_MODEL", "gpt-4-turbo-preview")
    
    def generate_summary(self, aggregates: list) -> str:
        """Generate summary from aggregates"""
        prompt = self._build_prompt(aggregates)
        
        response = self.client.chat.completions.create(
            model=self.model,
            messages=[
                {"role": "system", "content": "You are a financial analyst."},
                {"role": "user", "content": prompt}
            ],
            max_tokens=500
        )
        
        return response.choices[0].message.content
```

## Error Handling and Retry

### Circuit Breaker

```python
# utils/circuit_breaker.py
class CircuitBreaker:
    """Prevent cascading failures"""
    
    def __init__(self, failure_threshold: int, recovery_timeout: int):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.failures = {}
        self.last_failure_time = {}
    
    def is_open(self, service: str) -> bool:
        """Check if circuit is open"""
        if service not in self.failures:
            return False
        
        if self.failures[service] < self.failure_threshold:
            return False
        
        # Check if recovery timeout has passed
        if time.time() - self.last_failure_time[service] > self.recovery_timeout:
            self.failures[service] = 0
            return False
        
        return True
    
    def record_failure(self, service: str):
        """Record a failure"""
        self.failures[service] = self.failures.get(service, 0) + 1
        self.last_failure_time[service] = time.time()
    
    def record_success(self, service: str):
        """Record a success"""
        self.failures[service] = 0
```

## Deployment

### Worker Start Command

```bash
# Start worker with specific queues
celery -A app.celery_app worker \
    --loglevel=info \
    --concurrency=4 \
    --queues=fetch,embedding,sentiment \
    --max-tasks-per-child=1000

# Start worker for CPU-intensive tasks
celery -A app.celery_app worker \
    --loglevel=info \
    --pool=prefork \
    --concurrency=2 \
    --queues=embedding \
    --max-tasks-per-child=100
```

### Environment Variables

```bash
RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672//
REDIS_URL=redis://redis:6379/0
DATABASE_URL=postgresql://user:pass@postgres:5432/stockdb
CHROMA_HOST=chroma:8000
OPENAI_API_KEY=sk-...
NEWS_API_KEY=...
EMBEDDING_MODEL=text-embedding-3-large
LLM_MODEL=gpt-4-turbo-preview
LOG_LEVEL=INFO
```

## Monitoring

### Metrics

```python
# Prometheus metrics
- worker_tasks_total{task_name, status}
- worker_task_duration_seconds{task_name}
- worker_task_retries_total{task_name}
- worker_external_api_calls_total{source, status}
- worker_llm_tokens_used_total
```

### Health Check

```python
# Worker health check via Celery inspect
from celery import Celery

app = Celery()
inspect = app.control.inspect()

# Check active workers
active_workers = inspect.active()
if not active_workers:
    print("No active workers")

# Check worker stats
stats = inspect.stats()
print(f"Workers: {len(stats)}")
```
