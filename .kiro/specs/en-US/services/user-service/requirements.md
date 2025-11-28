# Requirements Document - User Service

## Introduction

The User Service is a Node.js-based microservice responsible for managing user profiles, stock portfolios (watchlists), usage quotas, and report history within the Stock Analysis Platform. It provides CRUD operations for user-specific data and enforces business rules such as stock limits and quota management. The service ensures data isolation between users and integrates with the Auth Service for authentication.

## Glossary

- **User Service**: The microservice managing user profiles and portfolios
- **User Profile**: Extended user information including quotas and preferences
- **Portfolio**: A user's collection of tracked stock symbols
- **Stock Symbol**: A unique ticker identifier (e.g., AAPL, TSLA)
- **Stock Limit**: Maximum number of stocks a user can track (default: 200)
- **LLM Quota**: Daily limit for LLM API calls per user
- **Report**: Generated analysis summary for a user's portfolio
- **Quota Reset**: Daily process that restores user quotas to default limits
- **User Preferences**: Customizable settings like timezone and notification preferences

## Requirements

### Requirement 1: User Profile Management

**User Story:** As a registered user, I want to view and update my profile, so that I can manage my account settings and preferences.

#### Acceptance Criteria

1. WHEN a user requests their profile, THE User Service SHALL return profile data including stock limit, LLM quota, and preferences
2. WHEN a user updates their preferences, THE User Service SHALL validate and store the new preferences
3. WHEN a user updates timezone, THE User Service SHALL validate timezone format against IANA timezone database
4. WHEN retrieving profile, THE User Service SHALL include current quota usage statistics
5. WHEN profile request completes, THE User Service SHALL respond within 200 milliseconds

### Requirement 2: Stock Portfolio Addition

**User Story:** As a user, I want to add stocks to my watchlist, so that I can track companies I'm interested in.

#### Acceptance Criteria

1. WHEN a user adds a stock symbol, THE User Service SHALL validate the symbol format (uppercase, 1-5 characters)
2. WHEN a user adds a valid stock, THE User Service SHALL check if user has reached stock limit
3. WHILE a user has fewer than their stock limit, THE User Service SHALL accept new stock additions
4. WHEN a stock is successfully added, THE User Service SHALL store it with timestamp
5. IF a user attempts to add duplicate stock, THEN THE User Service SHALL return error indicating stock already exists

### Requirement 3: Stock Portfolio Removal

**User Story:** As a user, I want to remove stocks from my watchlist, so that I can stop tracking companies I'm no longer interested in.

#### Acceptance Criteria

1. WHEN a user removes a stock symbol, THE User Service SHALL delete it from their portfolio
2. WHEN a stock is removed, THE User Service SHALL return success confirmation
3. IF a user attempts to remove non-existent stock, THEN THE User Service SHALL return error
4. WHEN a stock is removed, THE User Service SHALL not affect other users tracking the same stock
5. WHEN removal completes, THE User Service SHALL update user's stock count

### Requirement 4: Stock Portfolio Retrieval

**User Story:** As a user, I want to view my complete watchlist, so that I can see all stocks I'm tracking.

#### Acceptance Criteria

1. WHEN a user requests their portfolio, THE User Service SHALL return all tracked stock symbols
2. WHEN returning portfolio, THE User Service SHALL include metadata such as date added
3. WHEN portfolio is empty, THE User Service SHALL return empty array
4. WHEN portfolio is cached, THE User Service SHALL return cached data if less than 5 minutes old
5. WHEN portfolio request completes, THE User Service SHALL respond within 100 milliseconds

### Requirement 5: Bulk Stock Operations

**User Story:** As a user, I want to add multiple stocks at once, so that I can quickly set up my watchlist.

#### Acceptance Criteria

1. WHEN a user submits multiple stock symbols, THE User Service SHALL validate each symbol
2. WHEN adding multiple stocks, THE User Service SHALL check total count against stock limit
3. WHEN some symbols are invalid, THE User Service SHALL add valid symbols and return list of failed symbols
4. WHEN bulk operation completes, THE User Service SHALL return summary of successful and failed additions
5. IF bulk operation would exceed stock limit, THEN THE User Service SHALL reject entire operation

### Requirement 6: Quota Enforcement

**User Story:** As a system administrator, I want to enforce usage quotas, so that resources are fairly distributed among users.

#### Acceptance Criteria

1. WHEN a user performs quota-limited action, THE User Service SHALL check current quota usage
2. WHEN quota is available, THE User Service SHALL increment usage counter
3. IF quota is exceeded, THEN THE User Service SHALL reject request with quota exceeded error
4. WHEN quota resets daily, THE User Service SHALL restore quota to default limit
5. WHERE a user has admin role, THE User Service SHALL bypass quota checks

### Requirement 7: Report History Retrieval

**User Story:** As a user, I want to view my past analysis reports, so that I can track historical insights.

#### Acceptance Criteria

1. WHEN a user requests report history, THE User Service SHALL return reports ordered by date descending
2. WHEN filtering by date range, THE User Service SHALL return only reports within specified range
3. WHEN a specific report is requested, THE User Service SHALL return report details including storage URL
4. WHEN report does not exist, THE User Service SHALL return not found error
5. WHEN returning reports, THE User Service SHALL include metadata such as stock count and generation timestamp

### Requirement 8: Data Isolation and Security

**User Story:** As a user, I want my data to be private, so that other users cannot access my portfolio or reports.

#### Acceptance Criteria

1. WHEN querying data, THE User Service SHALL filter all queries by authenticated user's ID
2. WHEN a user attempts to access another user's data, THE User Service SHALL return authorization error
3. WHEN storing data, THE User Service SHALL always include user_id in records
4. WHEN deleting user data, THE User Service SHALL remove only data belonging to that user
5. WHEN validating access, THE User Service SHALL verify JWT token with Auth Service

### Requirement 9: Cache Management

**User Story:** As a system administrator, I want frequently accessed data to be cached, so that response times are optimized.

#### Acceptance Criteria

1. WHEN a user's portfolio is requested, THE User Service SHALL check Redis cache first
2. WHEN cache hit occurs, THE User Service SHALL return cached data
3. WHEN cache miss occurs, THE User Service SHALL query database and update cache
4. WHEN portfolio is modified, THE User Service SHALL invalidate cache for that user
5. WHEN cache entry expires after 5 minutes, THE User Service SHALL refresh from database on next request

### Requirement 10: Health Monitoring

**User Story:** As a system administrator, I want to monitor service health, so that I can ensure reliability.

#### Acceptance Criteria

1. WHEN health check endpoint is called, THE User Service SHALL return status within 1 second
2. WHEN database connection is healthy, THE User Service SHALL include database status in response
3. WHEN Redis connection is healthy, THE User Service SHALL include cache status in response
4. IF any dependency is unhealthy, THEN THE User Service SHALL return degraded status
5. WHEN service is starting, THE User Service SHALL return unavailable until dependencies are ready

### Requirement 11: Input Validation

**User Story:** As a developer, I want all inputs to be validated, so that data integrity is maintained.

#### Acceptance Criteria

1. WHEN receiving stock symbol, THE User Service SHALL validate format (1-5 uppercase letters)
2. WHEN receiving timezone, THE User Service SHALL validate against IANA timezone database
3. WHEN receiving preferences JSON, THE User Service SHALL validate structure and types
4. IF validation fails, THEN THE User Service SHALL return detailed validation error
5. WHEN validation succeeds, THE User Service SHALL sanitize inputs before database operations

### Requirement 12: Audit Logging

**User Story:** As a system administrator, I want user actions to be logged, so that I can audit system usage.

#### Acceptance Criteria

1. WHEN a user adds stock, THE User Service SHALL log action with user ID, symbol, and timestamp
2. WHEN a user removes stock, THE User Service SHALL log action with user ID, symbol, and timestamp
3. WHEN quota is exceeded, THE User Service SHALL log event with user ID and quota type
4. WHEN logging sensitive operations, THE User Service SHALL not log sensitive user data
5. WHEN critical error occurs, THE User Service SHALL emit alert to monitoring system
