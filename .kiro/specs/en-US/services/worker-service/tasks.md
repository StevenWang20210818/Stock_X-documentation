# Implementation Plan - Worker Service

- [ ] 1. Project Setup
  - Initialize Python project with Poetry or pip
  - Install Celery, SQLAlchemy, httpx, OpenAI SDK, ChromaDB client
  - Create project directory structure
  - Configure pytest and code quality tools
  - Create .env.example file
  - _Requirements: All requirements_

- [ ] 2. Celery Configuration
- [ ] 2.1 Configure Celery app
  - Create Celery instance with RabbitMQ broker
  - Configure Redis result backend
  - Set up task routing to different queues
  - Configure retry and timeout settings
  - Configure worker settings (concurrency, prefetch)
  - _Requirements: 7.1, 7.2, 7.3, 12.1, 12.2, 14.1, 14.2, 14.3, 14.4, 14.5_

- [ ] 2.2 Create base task classes
  - Implement base task with retry logic
  - Add progress tracking mixin
  - Create error handling base class
  - Implement logging mixin
  - _Requirements: 7.1, 7.2, 7.3, 11.1, 11.2, 11.3, 11.4, 11.5_

- [ ] 3. External API Integrations
- [ ] 3.1 Implement NewsAPI client
  - Create NewsAPI client class
  - Implement article fetching method
  - Add rate limiting handling
  - Implement error handling and retry
  - Write unit tests
  - _Requirements: 1.1, 1.2, 8.1, 8.2, 8.3, 8.4, 8.5_

- [ ] 3.2 Implement Alpha Vantage client
  - Create Alpha Vantage client class
  - Implement news fetching method
  - Add API key management
  - Implement rate limiting
  - Write unit tests
  - _Requirements: 1.1, 1.2, 8.1, 8.2, 8.3_

- [ ] 3.3 Implement circuit breaker
  - Create CircuitBreaker class
  - Implement failure tracking
  - Add recovery timeout logic
  - Integrate with API clients
  - Write unit tests
  - _Requirements: 7.3, 8.2, 8.3_

- [ ] 4. Core Services
- [ ] 4.1 Implement NewsFetcher service
  - Create multi-source fetcher
  - Implement source aggregation
  - Add circuit breaker integration
  - Implement timeout handling
  - Write unit tests
  - _Requirements: 1.1, 1.2, 1.3, 1.5, 8.1, 8.2, 8.3_

- [ ] 4.2 Implement ContentDeduplicator
  - Create content hash generation
  - Implement URL deduplication
  - Add database lookup for existing articles
  - Optimize with caching
  - Write unit tests
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

- [ ] 4.3 Implement EmbeddingService
  - Create embedding generation method
  - Integrate with OpenAI API
  - Add batch processing support
  - Implement error handling
  - Write unit tests
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 4.4 Implement SentimentAnalyzer
  - Create rule-based analyzer
  - Implement keyword extraction
  - Add confidence scoring
  - Write unit tests
  - _Requirements: 4.1, 4.2, 4.3, 4.5_

- [ ] 4.5 Implement LLMService
  - Create LLM client wrapper
  - Implement sentiment analysis with LLM
  - Add summary generation
  - Implement quota checking
  - Add token usage tracking
  - Write unit tests
  - _Requirements: 4.4, 9.1, 9.2, 9.3, 9.4, 9.5_

- [ ] 4.6 Implement VectorStore
  - Create ChromaDB client wrapper
  - Implement embedding storage
  - Add batch operations
  - Implement error handling
  - Write unit tests
  - _Requirements: 3.3, 10.1, 10.2, 10.3, 10.4, 10.5_

- [ ] 5. Task Implementations
- [ ] 5.1 Implement fetch_news_task
  - Create task function with retry logic
  - Integrate NewsFetcher service
  - Add progress tracking
  - Implement deduplication
  - Store articles in database
  - Enqueue downstream tasks (embedding)
  - Write integration tests
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5_

- [ ] 5.2 Implement embed_article_task
  - Create task function with retry logic
  - Integrate EmbeddingService
  - Store embeddings in VectorStore
  - Update article metadata
  - Enqueue sentiment analysis task
  - Write integration tests
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 5.3 Implement analyze_sentiment_task
  - Create task function with retry logic
  - Integrate SentimentAnalyzer
  - Add LLM fallback logic
  - Store sentiment in database
  - Handle quota checking for LLM
  - Write integration tests
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 9.1, 9.2, 9.3, 9.4, 9.5_

- [ ] 5.4 Implement aggregate_daily_data_task
  - Create task function with retry logic
  - Retrieve articles and sentiments
  - Calculate statistics (mean, median, std)
  - Extract top keywords
  - Upsert aggregate to database
  - Write integration tests
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

- [ ] 5.5 Implement generate_user_report_task
  - Create task function with retry logic
  - Retrieve user portfolio
  - Aggregate data for all stocks
  - Calculate sector breakdown
  - Identify highlights
  - Generate LLM summary if quota available
  - Store report in database
  - Write integration tests
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 9.1, 9.2, 9.3, 9.4_

- [ ] 6. Repository Layer
- [ ] 6.1 Implement ArticleRepository
  - Create article creation method
  - Implement get_by_id method
  - Add get_by_symbol_and_date method
  - Implement update_embedding_status
  - Write unit tests
  - _Requirements: 1.3, 2.1, 3.5, 5.1_

- [ ] 6.2 Implement SentimentRepository
  - Create sentiment creation method
  - Implement get_by_articles method
  - Add get_by_symbol_and_date method
  - Write unit tests
  - _Requirements: 4.3, 5.1_

- [ ] 6.3 Implement AggregateRepository
  - Create upsert method for aggregates
  - Implement get_by_symbols_and_date method
  - Write unit tests
  - _Requirements: 5.4_

- [ ] 6.4 Implement PortfolioRepository
  - Create get_by_user method
  - Write unit tests
  - _Requirements: 6.1_

- [ ] 6.5 Implement UserRepository
  - Create get_profile method
  - Implement increment_llm_usage method
  - Write unit tests
  - _Requirements: 6.2, 9.1, 9.2_

- [ ] 7. Error Handling and Retry
- [ ] 7.1 Implement retry decorators
  - Create exponential backoff decorator
  - Add jitter to retry delays
  - Implement max retry limit
  - _Requirements: 7.1, 7.2, 7.3_

- [ ] 7.2 Implement error logging
  - Configure structlog
  - Add context to error logs
  - Implement trace ID tracking
  - Add error alerting hooks
  - _Requirements: 7.4, 7.5, 13.1, 13.2, 13.3, 13.4, 13.5_

- [ ] 7.3 Implement fallback mechanisms
  - Add LLM fallback to rule-based
  - Implement neutral sentiment fallback
  - Add graceful degradation for vector store
  - _Requirements: 4.5, 9.3, 10.4_

- [ ] 8. Resource Management
- [ ] 8.1 Implement database connection pooling
  - Configure SQLAlchemy pool
  - Add connection health checks
  - Implement graceful connection handling
  - _Requirements: 12.1, 12.4_

- [ ] 8.2 Implement rate limiting
  - Create rate limiter for external APIs
  - Add per-source rate limits
  - Implement backoff on rate limit errors
  - _Requirements: 8.2, 12.2_

- [ ] 8.3 Implement memory management
  - Add memory usage monitoring
  - Implement worker restart on high memory
  - Configure max tasks per child
  - _Requirements: 12.3, 12.5_

- [ ] 9. Progress Tracking
  - Implement task state updates
  - Add progress percentage tracking
  - Store task metadata in result backend
  - Add timestamp tracking
  - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5_

- [ ] 10. Logging and Monitoring
- [ ] 10.1 Configure structured logging
  - Set up structlog
  - Add task context to logs
  - Implement log levels
  - Add sensitive data filtering
  - _Requirements: 13.1, 13.2, 13.3, 13.4_

- [ ] 10.2 Implement metrics collection
  - Add Prometheus metrics
  - Track task execution metrics
  - Monitor external API calls
  - Track LLM token usage
  - _Requirements: 9.5, 13.5_

- [ ] 10.3 Implement health monitoring
  - Add worker registration
  - Implement ping response
  - Add dependency health checks
  - Implement graceful shutdown
  - _Requirements: 15.1, 15.2, 15.3, 15.4, 15.5_

- [ ] 11. Testing
- [ ] 11.1 Write unit tests
  - Test all service classes
  - Test deduplication logic
  - Test circuit breaker
  - Test retry mechanisms
  - _Requirements: All requirements_

- [ ] 11.2 Write integration tests
  - Test complete task workflows
  - Test task chaining
  - Test error scenarios
  - Test retry behavior
  - _Requirements: All requirements_

- [ ] 11.3 Write performance tests
  - Test concurrent task processing
  - Test memory usage under load
  - Test external API rate limiting
  - _Requirements: 12.2, 12.3, 14.1, 14.2_

- [ ] 12. Docker Configuration
  - Create Dockerfile
  - Create docker-compose.yml for testing
  - Configure worker startup command
  - Add health check script
  - Document Docker usage
  - _Requirements: All requirements_

- [ ] 13. Documentation
  - Document task definitions and parameters
  - Document retry and error handling
  - Create troubleshooting guide
  - Document external API integrations
  - Add monitoring and alerting guide
  - _Requirements: All requirements_
