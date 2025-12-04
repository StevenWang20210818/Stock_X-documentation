# Design Document - Frontend Application

## Overview

The Frontend Application is a React-based single-page application (SPA) built with TypeScript, Redux Toolkit for state management, Material-UI for UI components, and Styled Components for styling. It provides a modern, responsive, and accessible user interface for the Stock Analysis Platform. The application implements secure authentication with memory-based access tokens and automatic token refresh, follows Material Design principles, and is optimized for performance and user experience.

## Architecture

### Technology Stack

- **Framework**: React 18.x
- **Language**: TypeScript 5.x
- **State Management**: Redux Toolkit 2.x
- **UI Library**: Material-UI (MUI) 5.x
- **Styling**: Styled Components 6.x
- **Routing**: React Router 6.x
- **HTTP Client**: Axios 1.x
- **Form Management**: React Hook Form 7.x
- **Data Visualization**: Recharts 2.x
- **WebSocket**: Socket.IO Client 4.x
- **Build Tool**: Vite 5.x
- **Testing**: Vitest, React Testing Library
- **Linting**: ESLint, Prettier

### Project Structure

```
frontend-app/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── main.tsx                 # Application entry point
│   ├── App.tsx                  # Root component
│   ├── theme.ts                 # MUI theme configuration
│   ├── routes/
│   │   ├── index.tsx            # Route configuration
│   │   ├── ProtectedRoute.tsx  # Auth guard component
│   │   └── PublicRoute.tsx     # Public route wrapper
│   ├── pages/
│   │   ├── auth/
│   │   │   ├── LoginPage.tsx
│   │   │   └── RegisterPage.tsx
│   │   ├── dashboard/
│   │   │   └── DashboardPage.tsx
│   │   ├── stocks/
│   │   │   ├── StocksPage.tsx
│   │   │   └── StockDetailPage.tsx
│   │   ├── reports/
│   │   │   └── ReportsPage.tsx
│   │   └── admin/
│   │       └── AdminPage.tsx
│   ├── components/
│   │   ├── layout/
│   │   │   ├── AppLayout.tsx
│   │   │   ├── Navbar.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Footer.tsx
│   │   ├── auth/
│   │   │   ├── LoginForm.tsx
│   │   │   └── RegisterForm.tsx
│   │   ├── stocks/
│   │   │   ├── StockList.tsx
│   │   │   ├── StockCard.tsx
│   │   │   ├── AddStockDialog.tsx
│   │   │   └── RemoveStockDialog.tsx
│   │   ├── charts/
│   │   │   ├── SentimentLineChart.tsx
│   │   │   ├── SentimentPieChart.tsx
│   │   │   └── SentimentBarChart.tsx
│   │   ├── common/
│   │   │   ├── LoadingSpinner.tsx
│   │   │   ├── ErrorBoundary.tsx
│   │   │   ├── ConfirmDialog.tsx
│   │   │   └── Notification.tsx
│   │   └── admin/
│   │       ├── SystemMetrics.tsx
│   │       └── UserList.tsx
│   ├── store/
│   │   ├── index.ts             # Redux store configuration
│   │   ├── slices/
│   │   │   ├── authSlice.ts     # Authentication state
│   │   │   ├── stocksSlice.ts   # Stocks state
│   │   │   ├── reportsSlice.ts  # Reports state
│   │   │   └── uiSlice.ts       # UI state (notifications, loading)
│   │   └── middleware/
│   │       └── tokenRefresh.ts  # Auto token refresh middleware
│   ├── services/
│   │   ├── api.ts               # Axios instance configuration
│   │   ├── authService.ts       # Auth API calls
│   │   ├── stocksService.ts     # Stocks API calls
│   │   ├── reportsService.ts    # Reports API calls
│   │   └── websocket.ts         # WebSocket connection
│   ├── hooks/
│   │   ├── useAuth.ts           # Authentication hook
│   │   ├── useStocks.ts         # Stocks management hook
│   │   ├── useWebSocket.ts      # WebSocket hook
│   │   └── useNotification.ts   # Notification hook
│   ├── utils/
│   │   ├── tokenManager.ts      # Token storage and retrieval
│   │   ├── validators.ts        # Form validators
│   │   ├── formatters.ts        # Data formatters
│   │   └── constants.ts         # App constants
│   └── types/
│       ├── auth.types.ts
│       ├── stock.types.ts
│       ├── report.types.ts
│       └── api.types.ts
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── Dockerfile
├── nginx.conf
├── package.json
├── tsconfig.json
├── vite.config.ts
└── .env.example
```

## Components and Interfaces

### 1. Authentication Flow

#### Login Process

```typescript
// Login flow
1. User enters credentials
2. LoginForm validates input
3. Dispatch login action
4. authService.login() calls POST /auth/login
5. On success:
   - Store access token in memory (Redux state)
   - Store refresh token in localStorage
   - Redirect to dashboard
6. On failure:
   - Display error message
   - Increment failed attempts
```

#### Token Management

```typescript
// Token storage strategy
interface TokenManager {
  // Access token (in memory only)
  getAccessToken(): string | null;
  setAccessToken(token: string): void;
  clearAccessToken(): void;
  
  // Refresh token (in localStorage)
  getRefreshToken(): string | null;
  setRefreshToken(token: string): void;
  clearRefreshToken(): void;
  
  // Token refresh
  isTokenExpiringSoon(): boolean;
  refreshTokens(): Promise<void>;
}

// Axios interceptor for auto token refresh
axios.interceptors.request.use(async (config) => {
  if (tokenManager.isTokenExpiringSoon()) {
    await tokenManager.refreshTokens();
  }
  
  const token = tokenManager.getAccessToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  
  return config;
});

// Handle 401 responses
axios.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      try {
        await tokenManager.refreshTokens();
        // Retry original request
        return axios.request(error.config);
      } catch {
        // Refresh failed, logout user
        store.dispatch(logout());
        return Promise.reject(error);
      }
    }
    return Promise.reject(error);
  }
);
```

### 2. Redux Store Structure

```typescript
// Root state
interface RootState {
  auth: AuthState;
  stocks: StocksState;
  reports: ReportsState;
  ui: UIState;
}

// Auth state
interface AuthState {
  user: User | null;
  accessToken: string | null;  // In memory only
  isAuthenticated: boolean;
  loading: boolean;
  error: string | null;
}

// Stocks state
interface StocksState {
  stocks: Stock[];
  selectedStock: Stock | null;
  analysisData: AnalysisData | null;
  loading: boolean;
  error: string | null;
}

// Reports state
interface ReportsState {
  reports: Report[];
  selectedReport: Report | null;
  loading: boolean;
  error: string | null;
}

// UI state
interface UIState {
  notifications: Notification[];
  sidebarOpen: boolean;
  theme: 'light' | 'dark';
}
```

### 3. API Service Layer

```typescript
// Base API configuration
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8000',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Auth service
export const authService = {
  async register(email: string, password: string): Promise<User> {
    const response = await api.post('/auth/register', { email, password });
    return response.data.user;
  },
  
  async login(email: string, password: string): Promise<AuthTokens> {
    const response = await api.post('/auth/login', { email, password });
    return response.data;
  },
  
  async refreshTokens(refreshToken: string): Promise<AuthTokens> {
    const response = await api.post('/auth/refresh', { refreshToken });
    return response.data;
  },
  
  async logout(refreshToken: string): Promise<void> {
    await api.post('/auth/logout', { refreshToken });
  },
  
  async getCurrentUser(): Promise<User> {
    const response = await api.get('/auth/me');
    return response.data.user;
  },
};

// Stocks service
export const stocksService = {
  async getStocks(): Promise<Stock[]> {
    const response = await api.get('/user/stocks');
    return response.data.stocks;
  },
  
  async addStock(symbol: string): Promise<Stock> {
    const response = await api.post('/user/stocks', { symbol });
    return response.data.stock;
  },
  
  async removeStock(symbol: string): Promise<void> {
    await api.delete(`/user/stocks/${symbol}`);
  },
  
  async getStockAnalysis(symbol: string): Promise<AnalysisData> {
    const response = await api.get(`/analysis/stock/${symbol}`);
    return response.data;
  },
};

// Reports service
export const reportsService = {
  async getReports(): Promise<Report[]> {
    const response = await api.get('/user/reports');
    return response.data.reports;
  },
  
  async getReport(date: string): Promise<Report> {
    const response = await api.get(`/user/reports/${date}`);
    return response.data.report;
  },
};
```

### 4. Component Examples

#### LoginForm Component

```typescript
import { useForm } from 'react-hook-form';
import { TextField, Button, Box, Alert } from '@mui/material';
import styled from 'styled-components';
import { useAppDispatch, useAppSelector } from '@/store';
import { login } from '@/store/slices/authSlice';

const FormContainer = styled(Box)`
  max-width: 400px;
  margin: 0 auto;
  padding: 2rem;
`;

interface LoginFormData {
  email: string;
  password: string;
}

export const LoginForm: React.FC = () => {
  const dispatch = useAppDispatch();
  const { loading, error } = useAppSelector((state) => state.auth);
  
  const { register, handleSubmit, formState: { errors } } = useForm<LoginFormData>();
  
  const onSubmit = async (data: LoginFormData) => {
    await dispatch(login(data));
  };
  
  return (
    <FormContainer>
      <form onSubmit={handleSubmit(onSubmit)}>
        {error && <Alert severity="error">{error}</Alert>}
        
        <TextField
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Invalid email address',
            },
          })}
          label="Email"
          type="email"
          fullWidth
          margin="normal"
          error={!!errors.email}
          helperText={errors.email?.message}
        />
        
        <TextField
          {...register('password', {
            required: 'Password is required',
            minLength: {
              value: 8,
              message: 'Password must be at least 8 characters',
            },
          })}
          label="Password"
          type="password"
          fullWidth
          margin="normal"
          error={!!errors.password}
          helperText={errors.password?.message}
        />
        
        <Button
          type="submit"
          variant="contained"
          fullWidth
          disabled={loading}
          sx={{ mt: 2 }}
        >
          {loading ? 'Logging in...' : 'Login'}
        </Button>
      </form>
    </FormContainer>
  );
};
```

#### StockCard Component

```typescript
import { Card, CardContent, Typography, IconButton, Chip } from '@mui/material';
import { Delete as DeleteIcon } from '@mui/icons-material';
import styled from 'styled-components';
import { Stock } from '@/types/stock.types';

const StyledCard = styled(Card)`
  cursor: pointer;
  transition: transform 0.2s;
  
  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  }
`;

const SentimentChip = styled(Chip)<{ sentiment: number }>`
  background-color: ${({ sentiment }) =>
    sentiment > 0.5 ? '#4caf50' : sentiment < -0.5 ? '#f44336' : '#ff9800'};
  color: white;
`;

interface StockCardProps {
  stock: Stock;
  onRemove: (symbol: string) => void;
  onClick: (symbol: string) => void;
}

export const StockCard: React.FC<StockCardProps> = ({ stock, onRemove, onClick }) => {
  return (
    <StyledCard onClick={() => onClick(stock.symbol)}>
      <CardContent>
        <Box display="flex" justifyContent="space-between" alignItems="center">
          <Typography variant="h5">{stock.symbol}</Typography>
          <IconButton
            onClick={(e) => {
              e.stopPropagation();
              onRemove(stock.symbol);
            }}
            size="small"
          >
            <DeleteIcon />
          </IconButton>
        </Box>
        
        <Typography variant="body2" color="text.secondary">
          {stock.name}
        </Typography>
        
        {stock.latestSentiment && (
          <Box mt={2}>
            <SentimentChip
              label={`Sentiment: ${(stock.latestSentiment * 100).toFixed(1)}%`}
              sentiment={stock.latestSentiment}
              size="small"
            />
          </Box>
        )}
      </CardContent>
    </StyledCard>
  );
};
```

### 5. Routing Configuration

```typescript
import { createBrowserRouter, Navigate } from 'react-router-dom';
import { ProtectedRoute } from './ProtectedRoute';
import { PublicRoute } from './PublicRoute';
import { AppLayout } from '@/components/layout/AppLayout';
import { LoginPage } from '@/pages/auth/LoginPage';
import { RegisterPage } from '@/pages/auth/RegisterPage';
import { DashboardPage } from '@/pages/dashboard/DashboardPage';
import { StocksPage } from '@/pages/stocks/StocksPage';
import { StockDetailPage } from '@/pages/stocks/StockDetailPage';
import { ReportsPage } from '@/pages/reports/ReportsPage';
import { AdminPage } from '@/pages/admin/AdminPage';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <Navigate to="/dashboard" replace />,
  },
  {
    path: '/login',
    element: (
      <PublicRoute>
        <LoginPage />
      </PublicRoute>
    ),
  },
  {
    path: '/register',
    element: (
      <PublicRoute>
        <RegisterPage />
      </PublicRoute>
    ),
  },
  {
    path: '/',
    element: (
      <ProtectedRoute>
        <AppLayout />
      </ProtectedRoute>
    ),
    children: [
      {
        path: 'dashboard',
        element: <DashboardPage />,
      },
      {
        path: 'stocks',
        element: <StocksPage />,
      },
      {
        path: 'stocks/:symbol',
        element: <StockDetailPage />,
      },
      {
        path: 'reports',
        element: <ReportsPage />,
      },
      {
        path: 'admin',
        element: <AdminPage />,
      },
    ],
  },
]);
```

## Material-UI Theme Configuration

```typescript
import { createTheme } from '@mui/material/styles';

export const theme = createTheme({
  palette: {
    primary: {
      main: '#1976d2',
      light: '#42a5f5',
      dark: '#1565c0',
    },
    secondary: {
      main: '#dc004e',
      light: '#e33371',
      dark: '#9a0036',
    },
    success: {
      main: '#4caf50',
    },
    warning: {
      main: '#ff9800',
    },
    error: {
      main: '#f44336',
    },
    background: {
      default: '#f5f5f5',
      paper: '#ffffff',
    },
  },
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
    h1: {
      fontSize: '2.5rem',
      fontWeight: 500,
    },
    h2: {
      fontSize: '2rem',
      fontWeight: 500,
    },
    h3: {
      fontSize: '1.75rem',
      fontWeight: 500,
    },
    h4: {
      fontSize: '1.5rem',
      fontWeight: 500,
    },
    h5: {
      fontSize: '1.25rem',
      fontWeight: 500,
    },
    h6: {
      fontSize: '1rem',
      fontWeight: 500,
    },
  },
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          textTransform: 'none',
          borderRadius: 8,
        },
      },
    },
    MuiCard: {
      styleOverrides: {
        root: {
          borderRadius: 12,
          boxShadow: '0 2px 8px rgba(0, 0, 0, 0.1)',
        },
      },
    },
  },
});
```

## WebSocket Integration

```typescript
import { io, Socket } from 'socket.io-client';
import { store } from '@/store';
import { updateStockAnalysis } from '@/store/slices/stocksSlice';

class WebSocketService {
  private socket: Socket | null = null;
  
  connect(token: string) {
    this.socket = io(import.meta.env.VITE_WS_URL || 'ws://localhost:8000', {
      auth: { token },
      reconnection: true,
      reconnectionDelay: 1000,
      reconnectionDelayMax: 5000,
      reconnectionAttempts: 5,
    });
    
    this.socket.on('connect', () => {
      console.log('WebSocket connected');
    });
    
    this.socket.on('disconnect', () => {
      console.log('WebSocket disconnected');
    });
    
    this.socket.on('analysis:complete', (data) => {
      store.dispatch(updateStockAnalysis(data));
    });
    
    this.socket.on('task:status', (data) => {
      // Handle task status updates
    });
  }
  
  disconnect() {
    if (this.socket) {
      this.socket.disconnect();
      this.socket = null;
    }
  }
  
  emit(event: string, data: any) {
    if (this.socket) {
      this.socket.emit(event, data);
    }
  }
}

export const websocketService = new WebSocketService();
```

## Error Handling

```typescript
// Error boundary component
export class ErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean; error: Error | null }
> {
  constructor(props: any) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error boundary caught:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <Box textAlign="center" p={4}>
          <Typography variant="h4" gutterBottom>
            Something went wrong
          </Typography>
          <Typography variant="body1" color="text.secondary" gutterBottom>
            {this.state.error?.message}
          </Typography>
          <Button
            variant="contained"
            onClick={() => window.location.reload()}
          >
            Reload Page
          </Button>
        </Box>
      );
    }
    
    return this.props.children;
  }
}

// API error handler
export const handleApiError = (error: any): string => {
  if (error.response) {
    // Server responded with error
    return error.response.data?.error?.message || 'An error occurred';
  } else if (error.request) {
    // Request made but no response
    return 'Network error. Please check your connection.';
  } else {
    // Something else happened
    return error.message || 'An unexpected error occurred';
  }
};
```

## Testing Strategy

### Unit Tests

```typescript
// Component test example
import { render, screen, fireEvent } from '@testing-library/react';
import { Provider } from 'react-redux';
import { LoginForm } from '@/components/auth/LoginForm';
import { store } from '@/store';

describe('LoginForm', () => {
  it('should render login form', () => {
    render(
      <Provider store={store}>
        <LoginForm />
      </Provider>
    );
    
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/password/i)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /login/i })).toBeInTheDocument();
  });
  
  it('should show validation errors', async () => {
    render(
      <Provider store={store}>
        <LoginForm />
      </Provider>
    );
    
    const submitButton = screen.getByRole('button', { name: /login/i });
    fireEvent.click(submitButton);
    
    expect(await screen.findByText(/email is required/i)).toBeInTheDocument();
    expect(await screen.findByText(/password is required/i)).toBeInTheDocument();
  });
});
```

### Integration Tests

```typescript
// API integration test
import { authService } from '@/services/authService';
import { setupServer } from 'msw/node';
import { rest } from 'msw';

const server = setupServer(
  rest.post('/auth/login', (req, res, ctx) => {
    return res(
      ctx.json({
        accessToken: 'mock-access-token',
        refreshToken: 'mock-refresh-token',
        user: { id: '1', email: 'test@example.com' },
      })
    );
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('authService', () => {
  it('should login successfully', async () => {
    const result = await authService.login('test@example.com', 'password123');
    
    expect(result.accessToken).toBe('mock-access-token');
    expect(result.user.email).toBe('test@example.com');
  });
});
```

## Deployment Configuration

### Dockerfile

```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Nginx Configuration

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API proxy (optional, if not using API gateway)
    location /api {
        proxy_pass http://api-gateway:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

### Environment Variables

```bash
# .env.example
VITE_API_URL=http://localhost:8000
VITE_WS_URL=ws://localhost:8000
VITE_APP_NAME=Stock Analysis Platform
VITE_TOKEN_REFRESH_THRESHOLD=120000  # 2 minutes in ms
VITE_SESSION_TIMEOUT=1800000  # 30 minutes in ms
```

## Performance Optimization

### Code Splitting

```typescript
// Lazy load routes
import { lazy, Suspense } from 'react';
import { LoadingSpinner } from '@/components/common/LoadingSpinner';

const DashboardPage = lazy(() => import('@/pages/dashboard/DashboardPage'));
const StocksPage = lazy(() => import('@/pages/stocks/StocksPage'));
const ReportsPage = lazy(() => import('@/pages/reports/ReportsPage'));

// Wrap with Suspense
<Suspense fallback={<LoadingSpinner />}>
  <DashboardPage />
</Suspense>
```

### Memoization

```typescript
import { memo, useMemo, useCallback } from 'react';

// Memoize expensive components
export const StockCard = memo<StockCardProps>(({ stock, onRemove, onClick }) => {
  // Component implementation
});

// Memoize expensive calculations
const sortedStocks = useMemo(() => {
  return stocks.sort((a, b) => b.sentiment - a.sentiment);
}, [stocks]);

// Memoize callbacks
const handleRemove = useCallback((symbol: string) => {
  dispatch(removeStock(symbol));
}, [dispatch]);
```

### Virtual Scrolling

```typescript
import { FixedSizeList } from 'react-window';

export const StockList: React.FC<{ stocks: Stock[] }> = ({ stocks }) => {
  const Row = ({ index, style }: any) => (
    <div style={style}>
      <StockCard stock={stocks[index]} />
    </div>
  );
  
  return (
    <FixedSizeList
      height={600}
      itemCount={stocks.length}
      itemSize={120}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
};
```

## Accessibility

```typescript
// Keyboard navigation
const handleKeyDown = (event: React.KeyboardEvent) => {
  if (event.key === 'Enter' || event.key === ' ') {
    onClick();
  }
};

// ARIA labels
<Button
  aria-label="Add new stock to portfolio"
  onClick={handleAddStock}
>
  Add Stock
</Button>

// Focus management
const inputRef = useRef<HTMLInputElement>(null);

useEffect(() => {
  inputRef.current?.focus();
}, []);

// Screen reader announcements
<div role="status" aria-live="polite" aria-atomic="true">
  {notification.message}
</div>
```

## Security Considerations

1. **Token Storage**
   - Access tokens stored in memory only (Redux state)
   - Refresh tokens in localStorage with httpOnly consideration
   - Clear all tokens on logout

2. **XSS Prevention**
   - React's built-in XSS protection
   - Sanitize user input when necessary
   - Use Content Security Policy headers

3. **CSRF Protection**
   - Use SameSite cookies if applicable
   - Include CSRF tokens for state-changing operations

4. **Secure Communication**
   - Always use HTTPS in production
   - Validate SSL certificates
   - Use secure WebSocket (wss://)

5. **Input Validation**
   - Client-side validation for UX
   - Never trust client-side validation alone
   - Server-side validation is primary

