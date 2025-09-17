# 🎓 Lesson: Docker - Containerization for TypeScript Applications

Welcome to the comprehensive study of Docker, the revolutionary containerization platform that has transformed how we build, ship, and run TypeScript applications. This lesson will elevate your understanding from basic containerization to architecting sophisticated multi-stage builds and production-ready deployment strategies.

## The Philosophy: Build Once, Run Anywhere

Docker's core innovation lies in packaging applications with their dependencies into lightweight, portable containers that run consistently across any environment. This eliminates the "it works on my machine" problem and enables seamless deployment from development to production.

## Core Architecture Principles

### 1. Multi-Stage Build Mastery

Multi-stage builds are essential for creating optimized TypeScript application containers:

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=18.19.0-alpine
ARG NGINX_VERSION=alpine3.19

# =========================================
# Stage 1: Dependencies and Build
# =========================================
FROM node:${NODE_VERSION} AS builder

# Set working directory
WORKDIR /app

# Copy package files first for better caching
COPY package.json package-lock.json ./
COPY tsconfig.json ./

# Install dependencies with cache mount
RUN --mount=type=cache,target=/root/.npm \
    npm ci --include=dev

# Copy source code
COPY src ./src
COPY public ./public

# Build the application
RUN npm run build && \
    npm run test && \
    npm prune --production

# =========================================
# Stage 2: Production Runtime
# =========================================
FROM node:${NODE_VERSION} AS runtime

# Create non-root user for security
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001

WORKDIR /app

# Copy built application and production dependencies
COPY --from=builder --chown=nextjs:nodejs /app/dist ./dist
COPY --from=builder --chown=nextjs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nextjs:nodejs /app/package.json ./

# Switch to non-root user
USER nextjs

EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1

CMD ["node", "dist/index.js"]
```

### 2. Frontend Application Containerization

**React/Vue/Angular with Nginx:**
```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=18.19.0-alpine
ARG NGINX_VERSION=alpine3.19

# =========================================
# Build Stage
# =========================================
FROM node:${NODE_VERSION} AS builder

WORKDIR /app

# Copy package files
COPY package.json package-lock.json ./

# Install dependencies with cache
RUN --mount=type=cache,target=/root/.npm \
    npm ci --frozen-lockfile

# Copy source and configuration files
COPY tsconfig.json vite.config.ts ./
COPY src ./src
COPY public ./public
COPY index.html ./

# Build the application
RUN npm run build

# =========================================
# Production Stage
# =========================================
FROM nginxinc/nginx-unprivileged:${NGINX_VERSION} AS production

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Copy built assets
COPY --from=builder --chown=nginx:nginx /app/dist /usr/share/nginx/html

USER nginx

EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/ || exit 1

ENTRYPOINT ["nginx", "-g", "daemon off;"]
```

## Advanced Docker Patterns

### 1. Development Environment Optimization

**Docker Compose for Development:**
```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: development
    volumes:
      - .:/usr/src/app
      - /usr/src/app/node_modules
    ports:
      - "3000:3000"
      - "9229:9229" # Debug port
    environment:
      - NODE_ENV=development
      - DEBUG=app:*
    command: npm run dev:debug
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp_dev
      POSTGRES_USER: developer
      POSTGRES_PASSWORD: devpass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### 2. Security Best Practices

**Secure Dockerfile:**
```dockerfile
# syntax=docker/dockerfile:1
FROM node:18-alpine AS base

# Install security updates
RUN apk update && apk upgrade && \
    apk add --no-cache dumb-init tini && \
    rm -rf /var/cache/apk/*

# Create non-root user
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

# Set secure directory permissions
WORKDIR /usr/src/app
RUN chown -R appuser:appgroup /usr/src/app

FROM base AS production

# Copy application files with proper ownership
COPY --chown=appuser:appgroup package*.json ./
COPY --chown=appuser:appgroup dist ./dist

# Install only production dependencies
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev --ignore-scripts && \
    npm cache clean --force

# Switch to non-root user
USER appuser

# Use tini as init system
ENTRYPOINT ["tini", "--"]

CMD ["node", "dist/server.js"]
```

## Performance Optimization Strategies

### 1. Build Cache Optimization

**.dockerignore Configuration:**
```dockerignore
# Dependencies
node_modules/
npm-debug.log*

# Build outputs
dist/
build/
coverage/

# Development files
.env.local
.env.development
*.log
.DS_Store

# Git and IDE
.git/
.gitignore
.vscode/

# Documentation
README.md
docs/
*.md

# CI/CD
.github/
docker-compose*.yml
```

**BuildKit Features:**
```dockerfile
# syntax=docker/dockerfile:1

FROM node:18-alpine AS base

# Use BuildKit cache mounts
RUN --mount=type=cache,target=/var/cache/apk \
    apk add --update git

# Cache npm dependencies
RUN --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
```

### 2. Image Size Optimization

**Minimal Base Images:**
```dockerfile
# Use distroless for maximum security and minimal size
FROM gcr.io/distroless/nodejs18-debian11 AS runtime

# Copy application
COPY --from=builder --chown=nonroot:nonroot /app/dist /app
COPY --from=builder --chown=nonroot:nonroot /app/node_modules /app/node_modules

WORKDIR /app
USER nonroot

CMD ["index.js"]
```

## CI/CD Integration

### 1. GitHub Actions Integration

```yaml
# .github/workflows/docker.yml
name: Docker Build and Deploy

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: ${{ github.event_name != 'pull_request' }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          target: production
```

### 2. Health Checks and Monitoring

```dockerfile
# Comprehensive health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD node healthcheck.js
```

**healthcheck.js:**
```typescript
import http from 'http';

const options = {
  hostname: 'localhost',
  port: 3000,
  path: '/api/health',
  method: 'GET',
  timeout: 5000,
};

const req = http.request(options, (res) => {
  if (res.statusCode === 200) {
    process.exit(0);
  } else {
    process.exit(1);
  }
});

req.on('error', () => {
  process.exit(1);
});

req.end();
```

## Advanced Docker Features

### 1. Multi-Architecture Builds

```dockerfile
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM node:18-alpine AS builder

ARG TARGETPLATFORM
ARG BUILDPLATFORM

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci

# Build application
COPY . .
RUN npm run build

FROM node:18-alpine AS runtime

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

CMD ["node", "dist/index.js"]
```

### 2. Production Deployment

**Kubernetes Deployment:**
```yaml
# k8s/deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: typescript-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: typescript-app
  template:
    metadata:
      labels:
        app: typescript-app
    spec:
      containers:
      - name: app
        image: ghcr.io/myorg/typescript-app:latest
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
```

## Debugging and Development

### 1. Development Debugging

```dockerfile
# Debug stage
FROM base AS debug

RUN npm install -g nodemon

EXPOSE 9229

CMD ["nodemon", "--inspect=0.0.0.0:9229", "src/index.ts"]
```

### 2. Docker Compose Override

```yaml
# docker-compose.override.yml
version: '3.8'

services:
  app:
    build:
      target: debug
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
    command: npm run dev
```

## Conclusion: Containerization Excellence

Docker represents the foundation of modern application deployment, enabling consistent, scalable, and secure TypeScript application delivery. By mastering Docker's advanced features, you gain the ability to create production-ready containerization strategies that scale from development to enterprise deployment.

The investment in comprehensive Docker knowledge pays dividends in simplified deployments, improved security, and enhanced scalability. As applications grow in complexity, Docker's containerization approach becomes essential for maintaining deployment consistency and operational efficiency.

For the most current documentation, advanced patterns, and emerging features, consult **Context7** and the official Docker documentation. The platform continues to evolve, incorporating the latest advances in containerization technology and security practices.