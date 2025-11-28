# Requirements Document - Analysis Service

## Introduction

The Analysis Service is a Python-based microservice built with FastAPI that coordinates data fetching, analysis, and aggregation for stock market information. It serves as the orchestration layer between the API layer and the Worker Service, managing task queuing, result aggregation, and providing query interfaces for analyzed data. The service handles scheduling of periodic tasks and provides real-time status updates on analysis operations.

## Glossary

- **Analysis Service**: The microservice coordinating data analysis operations
- **Task**: An asynchronous job executed by workers (fetch, embed, analyze)
- **Worker**: Background process executing tasks from the queue
- **Message Broker**: RabbitMQ instance managing task queues
- **Task Queue**: FIFO queue of pending tasks in RabbitMQ
- **Task Status**: Current state of a task (pending, running, success, failed)
- **Aggregation**: Process of combining multiple analysis results
- **Daily Aggregate**: Summary statistics for a stock symbol on a specific date
- **Ticker**: Stock symbol identifier
- **Article**: News article or content related to a stock
- **Sentiment Score**: Numerical value (-1.0 to 1.0) representing sentiment
- **Embedding**: Vector representation of article content
- **Vector Database**: ChromaDB or Milvus storing embeddings

## Requirements

### Requirement 1: Manual Analysis Trigger

**User Story:** As a user, I want to manually trigger analysis for my stocks, so that I can get immediate insights without waiting for scheduled runs.

#### Acceptance Criteria

1. WHEN a user triggers analysis, THE Analysis Service SHALL validate user authentication
2. WHEN trigger request is valid, THE Analysis Service SHALL enqueue fetch tasks for user's stock symbols
3. WHEN tasks are enqueued, THE Analysis Service SHALL return task IDs and estimated completion time
4. WHEN enqueueing tasks, THE Analysis Service SHALL deduplicate symbols across concurrent requests
5. IF queue is full, THEN THE Analysis Service SHALL return service unavailable error

### Requirement 2: Stock Data Retrieval

**User Story:** As a user, I want to retrieve latest analysis data for a stock, so that I can view current insights.

#### Acceptance Criteria

1. WHEN a user requests stock data, THE Analysis Service SHALL return latest articles, sentiment, and aggregates
2. WHEN data exists, THE Analysis Service SHALL return results within 500 milliseconds
3. WHEN data is cached, THE Analysis Service SHALL return cached results if less than 1 hour old
4. IF no data exists for symbol, THEN THE Analysis Service SHALL return empty result set
5. WHEN returning data, THE Analysis Service SHALL include metadata such as last update timestamp

### Requirement 3: User Analysis Results

**User Story:** As a user, I want to view my personalized analysis results, so that I can see insights for my portfolio.

#### Acceptance Criteria

1. WHEN a user requests their analysis, THE Analysis Service SHALL filter results by user's portfolio
2. WHEN returning results, THE Analysis Service SHALL aggregate data across all user's stocks
3. WHEN user has no stocks, THE Analysis Service SHALL return empty result
4. WHEN results are requested, THE Analysis Service SHALL include sentiment trends and key highlights
5. WHEN query completes, THE Analysis Service SHALL respond within 1 second

### Requirement 4: Task Status Monitoring

**User Story:** As a user, I want to check the status of my analysis tasks, so that I know when results will be available.

#### Acceptance Criteria

1. WHEN a user checks task status, THE Analysis Service SHALL query task state from result backend
2. WHEN task is running, THE Analysis Service SHALL return progress percentage if available
3. WHEN task completes, THE Analysis Service SHALL return success status with result summary
4. IF task fails, THEN THE Analysis Service SHALL return error details and retry information
5. WHEN multiple tasks are queried, THE Analysis Service SHALL return batch status within 200 milliseconds

### Requirement 5: Queue Status Monitoring

**User Story:** As a system administrator, I want to monitor queue health, so that I can ensure system is processing tasks efficiently.

#### Acceptance Criteria

1. WHEN queue status is requested, THE Analysis Service SHALL return pending, active, and failed task counts
2. WHEN queue length exceeds 1000 tasks, THE Analysis Service SHALL emit warning alert
3. WHEN workers are idle, THE Analysis Service SHALL report available worker capacity
4. WHEN returning queue status, THE Analysis Service SHALL include average processing time
5. WHEN queue status is checked, THE Analysis Service SHALL respond within 100 milliseconds

### Requirement 6: Scheduled Task Management

**User Story:** As a system administrator, I want to configure scheduled analysis tasks, so that data is automatically updated at optimal times.

#### Acceptance Criteria

1. WHEN schedule is configured, THE Analysis Service SHALL validate cron expression format
2. WHEN scheduled task triggers, THE Analysis Service SHALL enqueue tasks for all active users
3. WHEN schedule is updated, THE Analysis Service SHALL apply changes without service restart
4. WHEN scheduled task fails, THE Analysis Service SHALL log error and continue with next schedule
5. WHEN schedule is disabled, THE Analysis Service SHALL stop triggering new tasks

### Requirement 7: Data Deduplication

**User Story:** As a system administrator, I want to avoid duplicate data fetching, so that external API costs are minimized.

#### Acceptance Criteria

1. WHEN multiple users track same stock, THE Analysis Service SHALL fetch data only once
2. WHEN fetch task is already queued, THE Analysis Service SHALL not enqueue duplicate task
3. WHEN data is fetched, THE Analysis Service SHALL share results across all users tracking that stock
4. WHEN deduplicating, THE Analysis Service SHALL use symbol and time window as key
5. WHEN deduplicated fetch completes, THE Analysis Service SHALL notify all interested users

### Requirement 8: Article Query Interface

**User Story:** As a user, I want to search for articles related to my stocks, so that I can read detailed information.

#### Acceptance Criteria

1. WHEN a user searches articles, THE Analysis Service SHALL query database with filters
2. WHEN filtering by date range, THE Analysis Service SHALL return articles within specified period
3. WHEN filtering by sentiment, THE Analysis Service SHALL return articles matching sentiment criteria
4. WHEN pagination is requested, THE Analysis Service SHALL return specified page with limit
5. WHEN search completes, THE Analysis Service SHALL respond within 300 milliseconds

### Requirement 9: Sentiment Aggregation

**User Story:** As a user, I want to see aggregated sentiment for my stocks, so that I can gauge overall market sentiment.

#### Acceptance Criteria

1. WHEN aggregating sentiment, THE Analysis Service SHALL calculate average, median, and standard deviation
2. WHEN time period is specified, THE Analysis Service SHALL aggregate only articles within that period
3. WHEN returning aggregates, THE Analysis Service SHALL include article count and confidence score
4. WHEN insufficient data exists, THE Analysis Service SHALL return null with explanation
5. WHEN aggregation completes, THE Analysis Service SHALL cache results for 1 hour

### Requirement 10: Vector Search Interface

**User Story:** As a user, I want to find similar articles, so that I can discover related information.

#### Acceptance Criteria

1. WHEN a user searches by text query, THE Analysis Service SHALL generate query embedding
2. WHEN query embedding is generated, THE Analysis Service SHALL perform vector similarity search
3. WHEN returning results, THE Analysis Service SHALL include similarity scores
4. WHEN limiting results, THE Analysis Service SHALL return top N most similar articles
5. WHEN vector search completes, THE Analysis Service SHALL respond within 500 milliseconds

### Requirement 11: Health Monitoring

**User Story:** As a system administrator, I want to monitor service health, so that I can detect issues early.

#### Acceptance Criteria

1. WHEN health check is requested, THE Analysis Service SHALL verify database connectivity
2. WHEN checking health, THE Analysis Service SHALL verify RabbitMQ connectivity
3. WHEN checking health, THE Analysis Service SHALL verify Redis connectivity
4. IF any dependency is unhealthy, THEN THE Analysis Service SHALL return degraded status
5. WHEN health check completes, THE Analysis Service SHALL respond within 1 second

### Requirement 12: Error Handling and Retry

**User Story:** As a developer, I want robust error handling, so that transient failures don't cause data loss.

#### Acceptance Criteria

1. WHEN task enqueueing fails, THE Analysis Service SHALL retry up to 3 times with exponential backoff
2. WHEN database query fails, THE Analysis Service SHALL return error without exposing internal details
3. WHEN external service is unavailable, THE Analysis Service SHALL return service unavailable error
4. WHEN error occurs, THE Analysis Service SHALL log error with trace ID and context
5. IF critical error occurs, THEN THE Analysis Service SHALL emit alert to monitoring system
