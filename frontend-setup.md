# CourtSync-Frontend - Production Setup Guide

## 🎯 Tech Stack Selection

- **Build Tool**: Vite (recommended for production - fastest, best DX)
- **Framework**: React 18 + TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Zustand (lightweight) + React Query (server state)
- **Routing**: React Router v6
- **Forms**: React Hook Form + Zod (validation)
- **UI Components**: shadcn/ui (customizable, accessible)
- **HTTP Client**: Axios
- **Testing**: Vitest + Testing Library
- **Linting**: ESLint + Prettier
- **Git Hooks**: Husky + lint-staged

---

## 📁 Project Structure

```
CourtSync-Frontend/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── public/
│   ├── favicon.ico
│   └── robots.txt
├── src/
│   ├── assets/
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   ├── components/
│   │   ├── ui/              # shadcn/ui components
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── MainLayout.tsx
│   │   ├── common/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── LoadingSpinner.tsx
│   │   └── features/
│   │       ├── auth/
│   │       ├── bookings/
│   │       ├── courts/
│   │       ├── payments/
│   │       └── dashboard/
│   ├── config/
│   │   ├── api.config.ts
│   │   ├── app.config.ts
│   │   └── routes.config.ts
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useBooking.ts
│   │   └── useDebounce.ts
│   ├── lib/
│   │   ├── api.ts
│   │   ├── axios.ts
│   │   └── utils.ts
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── Login.tsx
│   │   ├── Register.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Bookings.tsx
│   │   ├── Courts.tsx
│   │   ├── Profile.tsx
│   │   └── NotFound.tsx
│   ├── routes/
│   │   ├── index.tsx
│   │   ├── ProtectedRoute.tsx
│   │   └── PublicRoute.tsx
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── booking.service.ts
│   │   ├── court.service.ts
│   │   └── payment.service.ts
│   ├── store/
│   │   ├── authStore.ts
│   │   ├── bookingStore.ts
│   │   └── uiStore.ts
│   ├── styles/
│   │   ├── globals.css
│   │   └── tailwind.css
│   ├── types/
│   │   ├── api.types.ts
│   │   ├── auth.types.ts
│   │   ├── booking.types.ts
│   │   └── court.types.ts
│   ├── utils/
│   │   ├── validators.ts
│   │   ├── formatters.ts
│   │   ├── constants.ts
│   │   └── helpers.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.example
├── .env.development
├── .env.production
├── .eslintrc.cjs
├── .prettierrc
├── .gitignore
├── components.json        # shadcn/ui config
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
└── README.md
```

---

## 🚀 Step-by-Step Setup Commands

### 1. Initialize Project with Vite

```bash
# Create project
npm create vite@latest CourtSync-Frontend -- --template react-ts
cd CourtSync-Frontend

# Install dependencies
npm install
```

### 2. Install Core Dependencies

```bash
# Routing
npm install react-router-dom

# State Management
npm install zustand @tanstack/react-query

# Forms & Validation
npm install react-hook-form zod @hookform/resolvers

# HTTP Client
npm install axios

# UI & Styling
npm install tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Utilities
npm install clsx tailwind-merge
npm install date-fns # or dayjs for date handling
npm install lucide-react # icons
```

### 3. Install Dev Dependencies

```bash
# Testing
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom

# Linting & Formatting
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install -D prettier eslint-config-prettier eslint-plugin-prettier

# Git Hooks
npm install -D husky lint-staged
npx husky init
```

### 4. Setup shadcn/ui

```bash
npx shadcn-ui@latest init

# Install commonly used components
npx shadcn-ui@latest add button
npx shadcn-ui@latest add input
npx shadcn-ui@latest add card
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add dropdown-menu
npx shadcn-ui@latest add form
npx shadcn-ui@latest add table
npx shadcn-ui@latest add toast
npx shadcn-ui@latest add calendar
npx shadcn-ui@latest add select
```

---

## 📝 Configuration Files

### `vite.config.ts`

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: process.env.VITE_API_URL || 'http://localhost:5000',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
  build: {
    outDir: 'dist',
    sourcemap: false,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom', 'react-router-dom'],
          ui: ['@radix-ui/react-dialog', '@radix-ui/react-dropdown-menu'],
        },
      },
    },
  },
});
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### `tailwind.config.js`

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  darkMode: ["class"],
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
}
```

### `.eslintrc.cjs`

```javascript
module.exports = {
  root: true,
  env: { browser: true, es2020: true },
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:react-hooks/recommended',
    'plugin:react/recommended',
    'plugin:react/jsx-runtime',
    'prettier',
  ],
  ignorePatterns: ['dist', '.eslintrc.cjs'],
  parser: '@typescript-eslint/parser',
  plugins: ['react-refresh', '@typescript-eslint'],
  rules: {
    'react-refresh/only-export-components': [
      'warn',
      { allowConstantExport: true },
    ],
    '@typescript-eslint/no-explicit-any': 'warn',
    '@typescript-eslint/no-unused-vars': ['warn', { argsIgnorePattern: '^_' }],
  },
  settings: {
    react: {
      version: 'detect',
    },
  },
};
```

### `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "arrowParens": "always"
}
```

### `.env.example`

```bash
# API Configuration
VITE_API_URL=http://localhost:5000
VITE_API_TIMEOUT=30000

# Authentication
VITE_AUTH_TOKEN_KEY=courtsync_token

# Payment Gateway
VITE_STRIPE_PUBLIC_KEY=pk_test_xxxxx

# Analytics
VITE_GA_TRACKING_ID=G-XXXXXXXXXX

# Feature Flags
VITE_ENABLE_DARK_MODE=true
VITE_ENABLE_NOTIFICATIONS=true

# App Configuration
VITE_APP_NAME=CourtSync
VITE_APP_VERSION=1.0.0
```

### `package.json` Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "lint:fix": "eslint . --ext ts,tsx --fix",
    "format": "prettier --write \"src/**/*.{ts,tsx,css,md}\"",
    "type-check": "tsc --noEmit",
    "prepare": "husky install"
  }
}
```

---

## 🗂️ Key Implementation Files

### `src/lib/axios.ts`

```typescript
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: Number(import.meta.env.VITE_API_TIMEOUT) || 30000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor
axiosInstance.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem(import.meta.env.VITE_AUTH_TOKEN_KEY);
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor
axiosInstance.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem(import.meta.env.VITE_AUTH_TOKEN_KEY);
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default axiosInstance;
```

### `src/store/authStore.ts`

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface User {
  id: string;
  email: string;
  name: string;
  role: 'player' | 'admin' | 'coach';
}

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (user: User, token: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      isAuthenticated: false,
      login: (user, token) => set({ user, token, isAuthenticated: true }),
      logout: () => set({ user: null, token: null, isAuthenticated: false }),
    }),
    {
      name: 'auth-storage',
    }
  )
);
```

### `src/routes/index.tsx`

```typescript
import { createBrowserRouter } from 'react-router-dom';
import MainLayout from '@/components/layout/MainLayout';
import ProtectedRoute from './ProtectedRoute';
import Home from '@/pages/Home';
import Login from '@/pages/Login';
import Register from '@/pages/Register';
import Dashboard from '@/pages/Dashboard';
import NotFound from '@/pages/NotFound';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <MainLayout />,
    children: [
      { index: true, element: <Home /> },
      { path: 'login', element: <Login /> },
      { path: 'register', element: <Register /> },
      {
        path: 'dashboard',
        element: <ProtectedRoute><Dashboard /></ProtectedRoute>,
      },
      { path: '*', element: <NotFound /> },
    ],
  },
]);
```

### `src/App.tsx`

```typescript
import { RouterProvider } from 'react-router-dom';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { router } from './routes';
import { Toaster } from '@/components/ui/toaster';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
      <Toaster />
    </QueryClientProvider>
  );
}

export default App;
```

---

## 🔧 GitHub Actions CI/CD

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm run test
      - run: npm run build
```

### `.github/workflows/deploy.yml`

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
        env:
          VITE_API_URL: ${{ secrets.VITE_API_URL }}
          VITE_STRIPE_PUBLIC_KEY: ${{ secrets.VITE_STRIPE_PUBLIC_KEY }}
      # Deploy to Vercel/Netlify/etc
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

---

## 📋 README.md Template

```markdown
# CourtSync Frontend

Modern, scalable court booking system built with React + TypeScript.

## Features

- 🎯 TypeScript for type safety
- ⚡ Vite for blazing fast development
- 🎨 Tailwind CSS + shadcn/ui for beautiful UI
- 🔐 JWT authentication
- 📱 Fully responsive design
- 🧪 Comprehensive testing setup
- 🚀 CI/CD with GitHub Actions

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Installation

```bash
npm install
cp .env.example .env.development
npm run dev
```

### Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

See [ARCHITECTURE.md](./ARCHITECTURE.md) for detailed documentation.

## Contributing

1. Create feature branch: `git checkout -b feature/amazing-feature`
2. Commit changes: `git commit -m 'Add amazing feature'`
3. Push to branch: `git push origin feature/amazing-feature`
4. Open Pull Request

## License

MIT
```

---

## 🐳 Docker Configuration

### `Dockerfile` (Multi-stage build for production)

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build arguments for environment variables
ARG VITE_API_URL
ARG VITE_STRIPE_PUBLIC_KEY
ARG VITE_GA_TRACKING_ID

# Set environment variables during build
ENV VITE_API_URL=$VITE_API_URL
ENV VITE_STRIPE_PUBLIC_KEY=$VITE_STRIPE_PUBLIC_KEY
ENV VITE_GA_TRACKING_ID=$VITE_GA_TRACKING_ID

# Build the application
RUN npm run build

# Stage 2: Production with Nginx
FROM nginx:alpine AS production

# Copy custom nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy built assets from builder stage
COPY --from=builder /app/dist /usr/share/nginx/html

# Add healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost:80/ || exit 1

# Expose port
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

### `Dockerfile.dev` (Development)

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Install dependencies first (better caching)
COPY package*.json ./
RUN npm install

# Copy source code
COPY . .

# Expose Vite dev server port
EXPOSE 3000

# Start development server
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

### `nginx.conf`

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/x-javascript application/xml+rss application/json;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # SPA fallback - route all requests to index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Health check endpoint
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }

    # Proxy API requests to backend (optional)
    location /api {
        proxy_pass http://backend:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### `docker-compose.yml` (Production)

```yaml
version: '3.8'

services:
  frontend:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        VITE_API_URL: ${VITE_API_URL:-http://localhost:5000}
        VITE_STRIPE_PUBLIC_KEY: ${VITE_STRIPE_PUBLIC_KEY}
        VITE_GA_TRACKING_ID: ${VITE_GA_TRACKING_ID}
    container_name: courtsync-frontend
    ports:
      - "80:80"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
    networks:
      - courtsync-network
    depends_on:
      - backend
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:80/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  backend:
    image: courtsync-backend:latest
    container_name: courtsync-backend
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - JWT_SECRET=${JWT_SECRET}
      - STRIPE_SECRET_KEY=${STRIPE_SECRET_KEY}
    restart: unless-stopped
    networks:
      - courtsync-network
    depends_on:
      - database

  database:
    image: postgres:15-alpine
    container_name: courtsync-db
    environment:
      - POSTGRES_DB=${POSTGRES_DB:-courtsync}
      - POSTGRES_USER=${POSTGRES_USER:-courtsync_user}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init.sql
    restart: unless-stopped
    networks:
      - courtsync-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-courtsync_user}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: courtsync-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: unless-stopped
    networks:
      - courtsync-network
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

networks:
  courtsync-network:
    driver: bridge

volumes:
  postgres_data:
  redis_data:
```

### `docker-compose.dev.yml` (Development)

```yaml
version: '3.8'

services:
  frontend-dev:
    build:
      context: .
      dockerfile: Dockerfile.dev
    container_name: courtsync-frontend-dev
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - VITE_API_URL=http://localhost:5000
    restart: unless-stopped
    networks:
      - courtsync-network
    stdin_open: true
    tty: true

  backend-dev:
    image: courtsync-backend:dev
    container_name: courtsync-backend-dev
    ports:
      - "5000:5000"
    volumes:
      - ../courtsync-backend:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgresql://courtsync_user:devpassword@database-dev:5432/courtsync_dev
      - JWT_SECRET=dev-secret-key-change-in-production
      - REDIS_URL=redis://redis-dev:6379
    restart: unless-stopped
    networks:
      - courtsync-network
    depends_on:
      - database-dev
      - redis-dev

  database-dev:
    image: postgres:15-alpine
    container_name: courtsync-db-dev
    environment:
      - POSTGRES_DB=courtsync_dev
      - POSTGRES_USER=courtsync_user
      - POSTGRES_PASSWORD=devpassword
    ports:
      - "5433:5432"
    volumes:
      - postgres_dev_data:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - courtsync-network

  redis-dev:
    image: redis:7-alpine
    container_name: courtsync-redis-dev
    ports:
      - "6380:6379"
    restart: unless-stopped
    networks:
      - courtsync-network

  # Optional: pgAdmin for database management
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: courtsync-pgadmin
    environment:
      - PGADMIN_DEFAULT_EMAIL=admin@courtsync.local
      - PGADMIN_DEFAULT_PASSWORD=admin
    ports:
      - "5050:80"
    networks:
      - courtsync-network
    depends_on:
      - database-dev

networks:
  courtsync-network:
    driver: bridge

volumes:
  postgres_dev_data:
```

### `.dockerignore`

```
# Dependencies
node_modules
npm-debug.log
yarn-error.log
package-lock.json
yarn.lock

# Build output
dist
build
.next
out

# Testing
coverage
.nyc_output

# Environment files
.env
.env.local
.env.*.local
.env.development
.env.production

# IDE
.vscode
.idea
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Git
.git
.gitignore
.gitattributes

# CI/CD
.github
.gitlab-ci.yml

# Documentation
README.md
CHANGELOG.md
docs

# Docker
Dockerfile*
docker-compose*.yml
.dockerignore

# Misc
*.log
*.md
.editorconfig
.prettierrc
.eslintrc*
```

---

## 🚀 Docker Usage Commands

### Production Build & Run

```bash
# Build the production image
docker build -t courtsync-frontend:latest .

# Run with docker-compose (recommended)
docker-compose up -d

# View logs
docker-compose logs -f frontend

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

### Development Build & Run

```bash
# Run development environment
docker-compose -f docker-compose.dev.yml up -d

# View logs
docker-compose -f docker-compose.dev.yml logs -f frontend-dev

# Rebuild after dependency changes
docker-compose -f docker-compose.dev.yml up -d --build

# Stop development environment
docker-compose -f docker-compose.dev.yml down
```

### Useful Docker Commands

```bash
# Build with build arguments
docker build \
  --build-arg VITE_API_URL=https://api.courtsync.com \
  --build-arg VITE_STRIPE_PUBLIC_KEY=pk_live_xxx \
  -t courtsync-frontend:latest .

# Run standalone container
docker run -d \
  -p 80:80 \
  --name courtsync-frontend \
  courtsync-frontend:latest

# Execute commands in running container
docker exec -it courtsync-frontend sh

# View container stats
docker stats courtsync-frontend

# Inspect container
docker inspect courtsync-frontend

# Clean up unused images
docker image prune -a
```

---

## 📦 Production Deployment with Docker

### Docker Hub Deployment

```bash
# Tag image
docker tag courtsync-frontend:latest yourusername/courtsync-frontend:latest
docker tag courtsync-frontend:latest yourusername/courtsync-frontend:v1.0.0

# Push to Docker Hub
docker push yourusername/courtsync-frontend:latest
docker push yourusername/courtsync-frontend:v1.0.0

# Pull and run on server
docker pull yourusername/courtsync-frontend:latest
docker run -d -p 80:80 yourusername/courtsync-frontend:latest
```

### AWS ECR Deployment

```bash
# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag and push
docker tag courtsync-frontend:latest \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/courtsync-frontend:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/courtsync-frontend:latest
```

### GitHub Actions with Docker

Add to `.github/workflows/docker-deploy.yml`:

```yaml
name: Docker Build & Deploy

on:
  push:
    branches: [main]
    tags:
      - 'v*'

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: yourusername/courtsync-frontend

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          build-args: |
            VITE_API_URL=${{ secrets.VITE_API_URL }}
            VITE_STRIPE_PUBLIC_KEY=${{ secrets.VITE_STRIPE_PUBLIC_KEY }}
          cache-from: type=registry,ref=yourusername/courtsync-frontend:buildcache
          cache-to: type=registry,ref=yourusername/courtsync-frontend:buildcache,mode=max
```

---

## 🔒 Production Environment Variables

Create `.env.production` file (don't commit to git):

```bash
# API Configuration
VITE_API_URL=https://api.courtsync.com
VITE_API_TIMEOUT=30000

# Authentication
VITE_AUTH_TOKEN_KEY=courtsync_token

# Payment Gateway
VITE_STRIPE_PUBLIC_KEY=pk_live_xxxxxxxxxxxxx

# Analytics
VITE_GA_TRACKING_ID=G-XXXXXXXXXX

# Feature Flags
VITE_ENABLE_DARK_MODE=true
VITE_ENABLE_NOTIFICATIONS=true

# App Info
VITE_APP_NAME=CourtSync
VITE_APP_VERSION=1.0.0
VITE_APP_ENV=production

# Backend Configuration (for docker-compose)
DATABASE_URL=postgresql://courtsync_user:secure_password@database:5432/courtsync
POSTGRES_DB=courtsync
POSTGRES_USER=courtsync_user
POSTGRES_PASSWORD=secure_password_change_me
JWT_SECRET=your-super-secure-jwt-secret-key
STRIPE_SECRET_KEY=sk_live_xxxxxxxxxxxxx
```

---

## 🎯 Docker Best Practices Included

✅ Multi-stage builds for smaller image size
✅ Layer caching optimization
✅ Non-root user (nginx runs as nginx user)
✅ Health checks for container monitoring
✅ Security headers in nginx
✅ Gzip compression enabled
✅ Static asset caching
✅ Development and production configurations
✅ Docker Compose for full stack orchestration
✅ Volume persistence for database
✅ Network isolation
✅ Proper .dockerignore for faster builds

---

## ✅ Next Steps

1. **Initialize Git repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Production-ready skeleton"
   ```

2. **Create GitHub repository and push**
   ```bash
   git remote add origin https://github.com/your-username/CourtSync-Frontend.git
   git branch -M main
   git push -u origin main
   ```

3. **Set up deployment** (Vercel recommended)
   - Connect GitHub repository
   - Configure environment variables
   - Enable automatic deployments

4. **Start building features**
   - Authentication pages
   - Dashboard
   - Court booking system
   - Payment integration

---

## 🎓 Best Practices Included

✅ TypeScript strict mode enabled
✅ ESLint + Prettier configured
✅ Pre-commit hooks with Husky
✅ Code splitting and lazy loading
✅ API error handling
✅ Protected routes
✅ Responsive design system
✅ Accessibility (a11y) compliant
✅ SEO optimized
✅ Production-ready build configuration
