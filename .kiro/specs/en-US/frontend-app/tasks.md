# Implementation Plan - Frontend Application

- [ ] 1. Project Setup and Configuration
  - Initialize React project with Vite and TypeScript
  - Install core dependencies (React, Redux Toolkit, MUI, Styled Components, React Router, Axios, React Hook Form, Recharts, Socket.IO Client)
  - Create project directory structure following design document
  - Configure ESLint and Prettier for code quality
  - Set up Vitest and React Testing Library
  - Create .env.example with all required environment variables
  - Configure tsconfig.json for strict type checking
  - _Requirements: All requirements depend on proper setup_

- [ ] 2. Theme and Styling Setup
  - Create MUI theme configuration with custom colors and typography
  - Set up Styled Components theme provider
  - Create global styles and CSS reset
  - Configure responsive breakpoints
  - Create reusable styled components for common patterns
  - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5_

- [ ] 3. Redux Store Configuration
- [ ] 3.1 Set up Redux store
  - Configure Redux Toolkit store
  - Set up Redux DevTools integration
  - Create root reducer combining all slices
  - Configure middleware for token refresh
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 3.2 Create auth slice
  - Define AuthState interface
  - Create login async thunk
  - Create register async thunk
  - Create logout async thunk
  - Create refresh tokens async thunk
  - Add reducers for auth state management
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 3.3 Create stocks slice
  - Define StocksState interface
  - Create fetch stocks async thunk
  - Create add stock async thunk
  - Create remove stock async thunk
  - Create fetch stock analysis async thunk
  - Add reducers for stocks state management
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 6.9, 7.1, 7.2, 7.3, 7.4, 7.5_

- [ ] 3.4 Create reports slice
  - Define ReportsState interface
  - Create fetch reports async thunk
  - Create fetch report by date async thunk
  - Add reducers for reports state management
  - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5_

- [ ] 3.5 Create UI slice
  - Define UIState interface
  - Create actions for notifications
  - Create actions for sidebar toggle
  - Create actions for theme toggle
  - Add reducers for UI state management
  - _Requirements: 13.1, 13.2, 13.3, 13.4, 13.5, 14.1, 14.2, 14.3, 14.4, 14.5_

- [ ] 4. API Services Layer
- [ ] 4.1 Configure Axios instance
  - Create base Axios instance with default config
  - Add request interceptor for token injection
  - Add request interceptor for auto token refresh
  - Add response interceptor for error handling
  - Add response interceptor for 401 handling
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 17.1, 17.2, 17.3, 17.4, 17.5_

- [ ] 4.2 Implement auth service
  - Create register API call
  - Create login API call
  - Create refresh tokens API call
  - Create logout API call
  - Create get current user API call
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 4.3 Implement stocks service
  - Create get stocks API call
  - Create add stock API call
  - Create remove stock API call
  - Create get stock analysis API call
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 6.9, 7.1, 7.2, 7.3, 7.4, 7.5_

- [ ] 4.4 Implement reports service
  - Create get reports API call
  - Create get report by date API call
  - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5_

- [ ] 5. Token Management
- [ ] 5.1 Implement TokenManager utility
  - Create getAccessToken function (from Redux state)
  - Create setAccessToken function (to Redux state)
  - Create clearAccessToken function
  - Create getRefreshToken function (from localStorage)
  - Create setRefreshToken function (to localStorage)
  - Create clearRefreshToken function
  - Create isTokenExpiringSoon function
  - Create refreshTokens function
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 17.1, 17.2, 17.3, 17.4, 17.5_

- [ ] 5.2 Implement auto token refresh middleware
  - Create Redux middleware for token refresh
  - Check token expiry before API calls
  - Trigger refresh when token expires soon
  - Handle refresh failures
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 6. Routing Configuration
- [ ] 6.1 Set up React Router
  - Configure browser router
  - Create route definitions
  - Set up nested routes for app layout
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 5.1, 5.2, 5.3, 5.4, 5.5_

- [ ] 6.2 Implement ProtectedRoute component
  - Check authentication status
  - Redirect to login if not authenticated
  - Restore session from refresh token if available
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [ ] 6.3 Implement PublicRoute component
  - Redirect to dashboard if already authenticated
  - Allow access to login/register pages
  - _Requirements: 4.4_

- [ ] 7. Authentication Pages and Components
- [ ] 7.1 Create LoginPage
  - Design login page layout
  - Integrate LoginForm component
  - Add link to register page
  - Handle login success redirect
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

- [ ] 7.2 Create LoginForm component
  - Create form with email and password fields
  - Implement form validation with React Hook Form
  - Display validation errors inline
  - Handle form submission
  - Display API errors
  - Show loading state during submission
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 13.1, 13.2, 13.3, 14.1, 14.2_

- [ ] 7.3 Create RegisterPage
  - Design register page layout
  - Integrate RegisterForm component
  - Add link to login page
  - Handle registration success redirect
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

- [ ] 7.4 Create RegisterForm component
  - Create form with email and password fields
  - Implement form validation with React Hook Form
  - Display password requirements on focus
  - Display validation errors inline
  - Handle form submission
  - Display API errors
  - Show loading state during submission
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 13.1, 13.2, 13.3, 14.1, 14.2_

- [ ] 8. Layout Components
- [ ] 8.1 Create AppLayout component
  - Design main layout with navbar and sidebar
  - Implement responsive layout for mobile
  - Add outlet for nested routes
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 12.1, 12.2, 12.3, 12.4, 12.5_

- [ ] 8.2 Create Navbar component
  - Design top navigation bar
  - Add logo and app name
  - Create user menu dropdown
  - Add logout functionality
  - Make responsive for mobile
  - _Requirements: 5.1, 5.2, 5.4, 5.5, 12.1, 12.2_

- [ ] 8.3 Create Sidebar component
  - Design sidebar with navigation links
  - Add icons for each menu item
  - Highlight active route
  - Implement collapsible sidebar for mobile
  - Add hamburger menu for mobile
  - _Requirements: 5.1, 5.2, 5.3, 12.1, 12.2, 12.3_

- [ ] 9. Dashboard Page
- [ ] 9.1 Create DashboardPage
  - Design dashboard layout
  - Fetch user stocks on mount
  - Display stock cards in grid
  - Show loading state while fetching
  - Handle empty state (no stocks)
  - _Requirements: 5.1, 7.1, 7.2, 14.1, 14.3_

- [ ] 9.2 Create StockCard component
  - Design card with stock symbol and name
  - Display latest sentiment score with color coding
  - Add click handler to navigate to details
  - Add remove button with confirmation
  - Style with Styled Components
  - _Requirements: 7.1, 7.2, 6.6, 6.7_

- [ ] 10. Stocks Management
- [ ] 10.1 Create StocksPage
  - Design stocks page layout
  - Display list of user stocks
  - Add "Add Stock" button
  - Fetch stocks on mount
  - Show loading and error states
  - _Requirements: 6.1, 6.2, 14.1, 14.3_

- [ ] 10.2 Create StockList component
  - Display stocks in grid or list view
  - Implement virtual scrolling for large lists
  - Add empty state message
  - _Requirements: 6.1, 16.3_

- [ ] 10.3 Create AddStockDialog component
  - Design dialog with stock symbol input
  - Implement symbol validation (uppercase, max 5 chars)
  - Add search/autocomplete functionality
  - Handle add stock submission
  - Display success/error messages
  - Close dialog on success
  - _Requirements: 6.2, 6.3, 6.4, 6.5, 13.1, 13.2, 13.3_

- [ ] 10.4 Create RemoveStockDialog component
  - Design confirmation dialog
  - Display stock symbol to be removed
  - Handle remove confirmation
  - Display success/error messages
  - Close dialog on success
  - _Requirements: 6.6, 6.7, 6.8, 13.1, 13.2_

- [ ] 10.5 Implement stock limit enforcement
  - Check stock count before allowing add
  - Disable add button when limit reached
  - Display limit message
  - _Requirements: 6.9_

- [ ] 11. Stock Detail Page
- [ ] 11.1 Create StockDetailPage
  - Design detail page layout
  - Fetch stock analysis on mount
  - Display stock information header
  - Show loading and error states
  - _Requirements: 7.2, 7.3, 7.4, 7.5, 14.1, 14.3_

- [ ] 11.2 Create ArticleList component
  - Display recent articles with sentiment
  - Show article title, source, and date
  - Add link to original article
  - Implement pagination or infinite scroll
  - _Requirements: 7.3_

- [ ] 11.3 Create SentimentLineChart component
  - Implement line chart with Recharts
  - Display sentiment score over time (30 days)
  - Add tooltips and axis labels
  - Make responsive
  - Handle empty data state
  - _Requirements: 7.4, 11.1, 11.4, 11.5_

- [ ] 12. Reports Page
- [ ] 12.1 Create ReportsPage
  - Design reports page layout
  - Fetch reports list on mount
  - Display reports by date
  - Show loading and error states
  - Handle empty state (no reports)
  - _Requirements: 8.1, 8.2, 14.1, 14.3_

- [ ] 12.2 Create ReportList component
  - Display reports in list format
  - Add click handler to view report details
  - Show report date and summary preview
  - _Requirements: 8.1, 8.2_

- [ ] 12.3 Create ReportDetail component
  - Display full report content
  - Show summary text and key insights
  - Display sentiment breakdown by stock
  - Add charts for visualization
  - _Requirements: 8.3, 8.4, 11.3_

- [ ] 12.4 Create SentimentBarChart component
  - Implement bar chart with Recharts
  - Compare sentiment across stocks
  - Add tooltips and axis labels
  - Make responsive
  - _Requirements: 11.3, 11.4, 11.5_

- [ ] 12.5 Create SentimentPieChart component
  - Implement pie chart with Recharts
  - Show portfolio sentiment distribution
  - Add legend and tooltips
  - Make responsive
  - _Requirements: 11.2, 11.4, 11.5_

- [ ] 13. WebSocket Integration
- [ ] 13.1 Create WebSocket service
  - Implement Socket.IO client connection
  - Add authentication with token
  - Configure reconnection strategy
  - Handle connection events
  - _Requirements: 9.1, 9.4_

- [ ] 13.2 Implement WebSocket event handlers
  - Handle 'analysis:complete' event
  - Handle 'task:status' event
  - Update Redux state on events
  - Display notifications for updates
  - _Requirements: 9.2, 9.3_

- [ ] 13.3 Integrate WebSocket with auth flow
  - Connect WebSocket on login
  - Disconnect WebSocket on logout
  - Reconnect on token refresh
  - _Requirements: 9.1, 9.5_

- [ ] 14. Admin Panel (Phase 4)
- [ ] 14.1 Create AdminPage
  - Design admin panel layout
  - Check user role for access
  - Fetch system metrics on mount
  - Display loading and error states
  - _Requirements: 10.1, 10.2_

- [ ] 14.2 Create SystemMetrics component
  - Display active users count
  - Show task queue status
  - Display service health indicators
  - Add refresh button
  - _Requirements: 10.3_

- [ ] 14.3 Create UserList component
  - Display list of users
  - Show email, role, and quota info
  - Add action buttons (view, edit)
  - Implement pagination
  - _Requirements: 10.4, 10.5_

- [ ] 15. Common Components
- [ ] 15.1 Create LoadingSpinner component
  - Design loading spinner with MUI CircularProgress
  - Create page-level loading component
  - Create inline loading component
  - _Requirements: 14.1, 14.2, 14.3_

- [ ] 15.2 Create ErrorBoundary component
  - Implement React error boundary
  - Display error message and stack trace
  - Add reload button
  - Log errors to console
  - _Requirements: 13.4, 13.5_

- [ ] 15.3 Create Notification component
  - Design notification snackbar with MUI
  - Support success, error, warning, info types
  - Add auto-dismiss functionality
  - Implement notification queue
  - _Requirements: 13.1, 13.2, 13.3, 13.4, 13.5_

- [ ] 15.4 Create ConfirmDialog component
  - Design reusable confirmation dialog
  - Support custom title and message
  - Add confirm and cancel buttons
  - Handle async actions
  - _Requirements: 6.6, 6.7_

- [ ] 15.5 Create Skeleton components
  - Create skeleton for stock cards
  - Create skeleton for lists
  - Create skeleton for charts
  - Match final component layout
  - _Requirements: 14.4_

- [ ] 16. Form Validation and Utilities
- [ ] 16.1 Create validation utilities
  - Email validation function
  - Password strength validation function
  - Stock symbol validation function
  - Create reusable validation schemas
  - _Requirements: 1.4, 1.5, 2.1, 6.3_

- [ ] 16.2 Create formatter utilities
  - Date formatter
  - Number formatter
  - Sentiment score formatter
  - Currency formatter
  - _Requirements: 7.3, 8.3, 11.1_

- [ ] 16.3 Create custom hooks
  - useAuth hook for authentication state
  - useStocks hook for stocks management
  - useWebSocket hook for WebSocket connection
  - useNotification hook for notifications
  - _Requirements: All requirements_

- [ ] 17. Accessibility Implementation
- [ ] 17.1 Add ARIA labels and roles
  - Add aria-label to all interactive elements
  - Add role attributes where needed
  - Add aria-live regions for announcements
  - _Requirements: 15.1, 15.2, 15.5_

- [ ] 17.2 Implement keyboard navigation
  - Add keyboard event handlers
  - Ensure all interactive elements are focusable
  - Add visible focus indicators
  - Implement skip links
  - _Requirements: 15.1_

- [ ] 17.3 Add screen reader support
  - Test with screen readers
  - Add descriptive labels
  - Announce dynamic content changes
  - _Requirements: 15.2, 15.5_

- [ ] 17.4 Implement responsive font sizing
  - Use relative units (rem, em)
  - Test with browser zoom
  - Ensure layout doesn't break
  - _Requirements: 15.3_

- [ ] 17.5 Add reduced motion support
  - Detect prefers-reduced-motion
  - Minimize animations when enabled
  - Provide alternative feedback
  - _Requirements: 15.4_

- [ ] 18. Performance Optimization
- [ ] 18.1 Implement code splitting
  - Lazy load route components
  - Split vendor bundles
  - Analyze bundle size
  - _Requirements: 16.5_

- [ ] 18.2 Add memoization
  - Memoize expensive components with React.memo
  - Use useMemo for expensive calculations
  - Use useCallback for event handlers
  - _Requirements: 16.2_

- [ ] 18.3 Implement virtual scrolling
  - Add react-window for long lists
  - Optimize stock list rendering
  - Optimize article list rendering
  - _Requirements: 16.3_

- [ ] 18.4 Add image optimization
  - Implement lazy loading for images
  - Use appropriate image formats
  - Add loading placeholders
  - _Requirements: 16.4_

- [ ] 18.5 Optimize initial load
  - Minimize initial bundle size
  - Preload critical resources
  - Defer non-critical scripts
  - Measure and optimize FCP, LCP
  - _Requirements: 16.1_

- [ ] 19. Testing
- [ ] 19.1 Write unit tests for components
  - Test LoginForm component
  - Test RegisterForm component
  - Test StockCard component
  - Test all common components
  - Achieve 80% code coverage
  - _Requirements: All requirements_

- [ ] 19.2 Write unit tests for Redux slices
  - Test auth slice reducers and thunks
  - Test stocks slice reducers and thunks
  - Test reports slice reducers and thunks
  - Test UI slice reducers
  - _Requirements: All requirements_

- [ ] 19.3 Write integration tests
  - Test authentication flow
  - Test stock management flow
  - Test report viewing flow
  - Test API service integration
  - _Requirements: All requirements_

- [ ] 19.4 Write E2E tests
  - Test complete user registration and login
  - Test stock add and remove workflow
  - Test navigation between pages
  - Test error scenarios
  - _Requirements: All requirements_

- [ ] 20. Docker Configuration
- [ ] 20.1 Create Dockerfile
  - Set up multi-stage build
  - Optimize for production
  - Configure Nginx
  - _Requirements: All requirements_

- [ ] 20.2 Create nginx.conf
  - Configure SPA routing
  - Set up gzip compression
  - Add security headers
  - Configure API proxy if needed
  - _Requirements: All requirements_

- [ ] 20.3 Create docker-compose.yml
  - Configure frontend service
  - Add volume mounts for development
  - Configure environment variables
  - _Requirements: All requirements_

- [ ] 21. Documentation
- [ ] 21.1 Write README
  - Add project description
  - Document installation steps
  - Document development workflow
  - Add build and deployment instructions
  - _Requirements: All requirements_

- [ ] 21.2 Document component API
  - Document props for all components
  - Add usage examples
  - Document custom hooks
  - _Requirements: All requirements_

- [ ] 21.3 Create environment variable documentation
  - List all required variables
  - Explain each variable purpose
  - Provide example values
  - _Requirements: All requirements_

- [ ] 22. Security Hardening
- [ ] 22.1 Implement secure token storage
  - Store access token in memory only
  - Store refresh token in localStorage
  - Clear tokens on logout
  - _Requirements: 17.1, 17.2_

- [ ] 22.2 Add input sanitization
  - Sanitize user inputs where needed
  - Prevent XSS attacks
  - Validate all form inputs
  - _Requirements: 17.5_

- [ ] 22.3 Implement session timeout
  - Track user activity
  - Auto-logout after 30 minutes of inactivity
  - Show warning before logout
  - _Requirements: 17.5_

- [ ] 22.4 Add Content Security Policy
  - Configure CSP headers in Nginx
  - Test CSP configuration
  - Fix any CSP violations
  - _Requirements: 17.5_

- [ ] 23. Final Integration and Testing
- [ ] 23.1 Integration with backend services
  - Test with auth service
  - Test with user service
  - Test with analysis service
  - Verify all API endpoints
  - _Requirements: All requirements_

- [ ] 23.2 Cross-browser testing
  - Test on Chrome, Firefox, Safari, Edge
  - Fix browser-specific issues
  - Verify responsive design
  - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5_

- [ ] 23.3 Performance testing
  - Measure page load times
  - Test with slow network
  - Optimize based on results
  - _Requirements: 16.1, 16.2, 16.3, 16.4, 16.5_

- [ ] 23.4 Accessibility audit
  - Run automated accessibility tests
  - Manual testing with screen readers
  - Fix all accessibility issues
  - _Requirements: 15.1, 15.2, 15.3, 15.4, 15.5_

- [ ] 23.5 Security audit
  - Review token management
  - Test for XSS vulnerabilities
  - Test for CSRF vulnerabilities
  - Review all security measures
  - _Requirements: 17.1, 17.2, 17.3, 17.4, 17.5_

