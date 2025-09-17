# 🎓 Lesson: Fastify - High-Performance Web Framework

Welcome to the comprehensive study of Fastify, the fast and low-overhead web framework for Node.js that delivers exceptional performance without sacrificing developer experience. This lesson will transform your understanding from basic HTTP server concepts to architecting enterprise-grade APIs with advanced TypeScript integration, sophisticated plugin systems, and production-ready optimization strategies.

## The Philosophy: Speed Through Simplicity

Fastify's core innovation lies in its focus on performance and developer experience, achieving up to 30,000 requests per second while maintaining an intuitive, Express-like API. Built with TypeScript in mind, Fastify provides first-class type safety and schema validation that scales from prototypes to production systems.

## Core Architecture Principles

### 1. TypeScript-First Configuration

Modern Fastify applications leverage TypeScript for type safety and enhanced developer experience:

```typescript
import Fastify, { FastifyInstance, FastifyRequest, FastifyReply } from 'fastify';
import { TypeBoxTypeProvider } from '@fastify/type-provider-typebox';
import { Type, Static } from '@sinclair/typebox';

// Schema definitions with TypeBox
const UserSchema = Type.Object({
  id: Type.String({ format: 'uuid' }),
  name: Type.String({ minLength: 1, maxLength: 100 }),
  email: Type.String({ format: 'email' }),
  age: Type.Optional(Type.Integer({ minimum: 0, maximum: 150 })),
  preferences: Type.Object({
    theme: Type.Union([Type.Literal('light'), Type.Literal('dark')]),
    notifications: Type.Boolean(),
  }),
  createdAt: Type.String({ format: 'date-time' }),
});

const CreateUserSchema = Type.Omit(UserSchema, ['id', 'createdAt']);
const UpdateUserSchema = Type.Partial(CreateUserSchema);

type User = Static<typeof UserSchema>;
type CreateUser = Static<typeof CreateUserSchema>;
type UpdateUser = Static<typeof UpdateUserSchema>;

// Application setup with type provider
const app: FastifyInstance = Fastify({
  logger: {
    level: 'info',
    serializers: {
      req: (req) => ({
        method: req.method,
        url: req.url,
        headers: req.headers,
        remoteAddress: req.ip,
      }),
      res: (res) => ({
        statusCode: res.statusCode,
        responseTime: res.responseTime,
      }),
    },
  },
  ajv: {
    customOptions: {
      removeAdditional: 'all',
      coerceTypes: 'array',
      useDefaults: true,
    },
    plugins: [
      require('ajv-formats'),
      require('ajv-errors'),
    ],
  },
}).withTypeProvider<TypeBoxTypeProvider>();

export { app, UserSchema, CreateUserSchema, UpdateUserSchema };
export type { User, CreateUser, UpdateUser };
```

### 2. Advanced Plugin Architecture

**Custom Plugin Development:**
```typescript
// plugins/database-plugin.ts
import { FastifyPluginAsync, FastifyPluginOptions } from 'fastify';
import fp from 'fastify-plugin';
import { Pool, PoolClient } from 'pg';

interface DatabasePluginOptions extends FastifyPluginOptions {
  connectionString: string;
  maxConnections?: number;
  idleTimeoutMillis?: number;
  ssl?: boolean;
}

interface DatabasePlugin {
  db: {
    pool: Pool;
    query: <T = any>(text: string, params?: any[]) => Promise<T[]>;
    getClient: () => Promise<PoolClient>;
    transaction: <T>(callback: (client: PoolClient) => Promise<T>) => Promise<T>;
  };
}

const databasePlugin: FastifyPluginAsync<DatabasePluginOptions> = async (
  fastify,
  options
) => {
  const pool = new Pool({
    connectionString: options.connectionString,
    max: options.maxConnections || 20,
    idleTimeoutMillis: options.idleTimeoutMillis || 30000,
    ssl: options.ssl,
  });

  // Test connection
  try {
    const client = await pool.connect();
    await client.query('SELECT NOW()');
    client.release();
    fastify.log.info('Database connection established');
  } catch (error) {
    fastify.log.error('Database connection failed:', error);
    throw error;
  }

  // Database utilities
  const db = {
    pool,
    
    async query<T = any>(text: string, params?: any[]): Promise<T[]> {
      const start = Date.now();
      try {
        const result = await pool.query(text, params);
        const duration = Date.now() - start;
        
        fastify.log.debug('Query executed', {
          query: text,
          params,
          duration,
          rows: result.rowCount,
        });
        
        return result.rows;
      } catch (error) {
        fastify.log.error('Query failed', { query: text, params, error });
        throw error;
      }
    },

    async getClient(): Promise<PoolClient> {
      return await pool.connect();
    },

    async transaction<T>(callback: (client: PoolClient) => Promise<T>): Promise<T> {
      const client = await pool.connect();
      
      try {
        await client.query('BEGIN');
        const result = await callback(client);
        await client.query('COMMIT');
        return result;
      } catch (error) {
        await client.query('ROLLBACK');
        throw error;
      } finally {
        client.release();
      }
    },
  };

  // Decorate Fastify instance
  fastify.decorate('db', db);

  // Graceful shutdown
  fastify.addHook('onClose', async () => {
    await pool.end();
    fastify.log.info('Database pool closed');
  });
};

export default fp(databasePlugin, {
  name: 'database-plugin',
  dependencies: [],
});

// Type augmentation
declare module 'fastify' {
  interface FastifyInstance extends DatabasePlugin {}
}
```

### 3. Advanced Route Patterns

**RESTful API with Full Type Safety:**
```typescript
// routes/users.ts
import { FastifyInstance } from 'fastify';
import { UserSchema, CreateUserSchema, UpdateUserSchema } from '../schemas/user';

export default async function userRoutes(fastify: FastifyInstance) {
  // Get all users with pagination
  fastify.get('/users', {
    schema: {
      querystring: Type.Object({
        page: Type.Optional(Type.Integer({ minimum: 1, default: 1 })),
        limit: Type.Optional(Type.Integer({ minimum: 1, maximum: 100, default: 10 })),
        search: Type.Optional(Type.String({ minLength: 1 })),
        sortBy: Type.Optional(Type.Union([
          Type.Literal('name'),
          Type.Literal('email'),
          Type.Literal('createdAt'),
        ])),
        sortOrder: Type.Optional(Type.Union([
          Type.Literal('asc'),
          Type.Literal('desc'),
        ])),
      }),
      response: {
        200: Type.Object({
          users: Type.Array(UserSchema),
          pagination: Type.Object({
            page: Type.Integer(),
            limit: Type.Integer(),
            total: Type.Integer(),
            pages: Type.Integer(),
          }),
        }),
      },
      tags: ['users'],
      description: 'Retrieve users with pagination and filtering',
    },
  }, async (request, reply) => {
    const { page, limit, search, sortBy, sortOrder } = request.query;
    
    try {
      const offset = (page - 1) * limit;
      const whereClause = search ? `WHERE name ILIKE $3 OR email ILIKE $3` : '';
      const orderClause = sortBy ? `ORDER BY ${sortBy} ${sortOrder || 'asc'}` : 'ORDER BY created_at DESC';
      
      const [users, countResult] = await Promise.all([
        fastify.db.query(`
          SELECT * FROM users 
          ${whereClause}
          ${orderClause}
          LIMIT $1 OFFSET $2
        `, search ? [limit, offset, `%${search}%`] : [limit, offset]),
        
        fastify.db.query(`
          SELECT COUNT(*) as total FROM users ${whereClause}
        `, search ? [`%${search}%`] : []),
      ]);

      const total = parseInt(countResult[0].total);
      const pages = Math.ceil(total / limit);

      return reply.code(200).send({
        users,
        pagination: { page, limit, total, pages },
      });
    } catch (error) {
      fastify.log.error('Failed to fetch users:', error);
      return reply.code(500).send({ error: 'Internal server error' });
    }
  });

  // Create user
  fastify.post('/users', {
    schema: {
      body: CreateUserSchema,
      response: {
        201: UserSchema,
        400: Type.Object({
          error: Type.String(),
          details: Type.Optional(Type.Array(Type.String())),
        }),
      },
    },
    preHandler: [fastify.authenticate], // Custom auth hook
  }, async (request, reply) => {
    const userData = request.body;
    
    try {
      const userId = fastify.generateId();
      const user = await fastify.db.query(`
        INSERT INTO users (id, name, email, age, preferences, created_at)
        VALUES ($1, $2, $3, $4, $5, NOW())
        RETURNING *
      `, [
        userId,
        userData.name,
        userData.email,
        userData.age,
        JSON.stringify(userData.preferences),
      ]);

      return reply.code(201).send(user[0]);
    } catch (error) {
      if (error.code === '23505') { // Unique violation
        return reply.code(400).send({
          error: 'User with this email already exists',
        });
      }
      
      fastify.log.error('Failed to create user:', error);
      return reply.code(500).send({ error: 'Internal server error' });
    }
  });

  // Update user
  fastify.patch('/users/:id', {
    schema: {
      params: Type.Object({
        id: Type.String({ format: 'uuid' }),
      }),
      body: UpdateUserSchema,
      response: {
        200: UserSchema,
        404: Type.Object({ error: Type.String() }),
      },
    },
  }, async (request, reply) => {
    const { id } = request.params;
    const updates = request.body;
    
    try {
      const updateFields = Object.keys(updates)
        .map((key, index) => `${key} = $${index + 2}`)
        .join(', ');
      
      const values = [id, ...Object.values(updates)];
      
      const user = await fastify.db.query(`
        UPDATE users 
        SET ${updateFields}, updated_at = NOW()
        WHERE id = $1
        RETURNING *
      `, values);

      if (user.length === 0) {
        return reply.code(404).send({ error: 'User not found' });
      }

      return reply.code(200).send(user[0]);
    } catch (error) {
      fastify.log.error('Failed to update user:', error);
      return reply.code(500).send({ error: 'Internal server error' });
    }
  });
}
```

## Advanced Features and Patterns

### 1. Authentication and Authorization

```typescript
// plugins/auth-plugin.ts
import jwt from '@fastify/jwt';
import { FastifyRequest, FastifyReply } from 'fastify';

interface JWTPayload {
  userId: string;
  email: string;
  role: string;
  permissions: string[];
}

declare module '@fastify/jwt' {
  interface FastifyJWT {
    payload: JWTPayload;
    user: JWTPayload;
  }
}

export default async function authPlugin(fastify: FastifyInstance) {
  // Register JWT plugin
  await fastify.register(jwt, {
    secret: process.env.JWT_SECRET!,
    sign: {
      algorithm: 'HS256',
      expiresIn: '1h',
    },
    verify: {
      algorithms: ['HS256'],
    },
  });

  // Authentication decorator
  fastify.decorate('authenticate', async function(
    request: FastifyRequest,
    reply: FastifyReply
  ) {
    try {
      await request.jwtVerify();
    } catch (error) {
      return reply.code(401).send({ error: 'Authentication required' });
    }
  });

  // Authorization decorator
  fastify.decorate('authorize', (permissions: string[]) => {
    return async function(request: FastifyRequest, reply: FastifyReply) {
      await request.jwtVerify();
      
      const userPermissions = request.user.permissions;
      const hasPermission = permissions.some(permission =>
        userPermissions.includes(permission)
      );

      if (!hasPermission) {
        return reply.code(403).send({ error: 'Insufficient permissions' });
      }
    };
  });

  // Role-based access control
  fastify.decorate('requireRole', (roles: string[]) => {
    return async function(request: FastifyRequest, reply: FastifyReply) {
      await request.jwtVerify();
      
      if (!roles.includes(request.user.role)) {
        return reply.code(403).send({ error: 'Access denied' });
      }
    };
  });
}

// Type augmentation
declare module 'fastify' {
  interface FastifyInstance {
    authenticate: (request: FastifyRequest, reply: FastifyReply) => Promise<void>;
    authorize: (permissions: string[]) => (request: FastifyRequest, reply: FastifyReply) => Promise<void>;
    requireRole: (roles: string[]) => (request: FastifyRequest, reply: FastifyReply) => Promise<void>;
  }
}
```

### 2. Error Handling and Logging

```typescript
// plugins/error-handler.ts
export default async function errorHandlerPlugin(fastify: FastifyInstance) {
  // Global error handler
  fastify.setErrorHandler(async (error, request, reply) => {
    const { method, url, ip, headers } = request;
    
    // Log error with context
    fastify.log.error({
      error: {
        message: error.message,
        stack: error.stack,
        code: error.code,
      },
      request: {
        method,
        url,
        ip,
        userAgent: headers['user-agent'],
        userId: request.user?.userId,
      },
    }, 'Request error occurred');

    // Handle different error types
    if (error.validation) {
      return reply.code(400).send({
        error: 'Validation Error',
        details: error.validation.map(err => ({
          field: err.instancePath,
          message: err.message,
          value: err.data,
        })),
      });
    }

    if (error.statusCode === 401) {
      return reply.code(401).send({
        error: 'Authentication Required',
        message: 'Please provide valid credentials',
      });
    }

    if (error.statusCode === 403) {
      return reply.code(403).send({
        error: 'Access Denied',
        message: 'Insufficient permissions for this operation',
      });
    }

    if (error.statusCode === 404) {
      return reply.code(404).send({
        error: 'Not Found',
        message: 'The requested resource was not found',
      });
    }

    // Handle database errors
    if (error.code === '23505') {
      return reply.code(409).send({
        error: 'Conflict',
        message: 'Resource already exists',
      });
    }

    // Default error response
    const statusCode = error.statusCode || 500;
    const message = statusCode === 500 
      ? 'Internal Server Error' 
      : error.message;

    return reply.code(statusCode).send({
      error: 'Server Error',
      message,
      ...(process.env.NODE_ENV === 'development' && {
        stack: error.stack,
      }),
    });
  });

  // Not found handler
  fastify.setNotFoundHandler(async (request, reply) => {
    fastify.log.warn({
      method: request.method,
      url: request.url,
      ip: request.ip,
    }, 'Route not found');

    return reply.code(404).send({
      error: 'Not Found',
      message: `Route ${request.method} ${request.url} not found`,
    });
  });
}
```

### 3. Performance Optimization

```typescript
// plugins/performance-plugin.ts
export default async function performancePlugin(fastify: FastifyInstance) {
  // Request timing
  fastify.addHook('onRequest', async (request) => {
    request.startTime = Date.now();
  });

  fastify.addHook('onSend', async (request, reply, payload) => {
    const responseTime = Date.now() - request.startTime;
    reply.header('X-Response-Time', `${responseTime}ms`);
    
    // Log slow requests
    if (responseTime > 1000) {
      fastify.log.warn({
        method: request.method,
        url: request.url,
        responseTime,
      }, 'Slow request detected');
    }
  });

  // Memory usage monitoring
  fastify.addHook('onResponse', async (request, reply) => {
    const memUsage = process.memoryUsage();
    const heapUsedMB = memUsage.heapUsed / 1024 / 1024;
    
    if (heapUsedMB > 512) { // Alert if > 512MB
      fastify.log.warn({
        heapUsed: `${heapUsedMB.toFixed(2)}MB`,
        rss: `${(memUsage.rss / 1024 / 1024).toFixed(2)}MB`,
      }, 'High memory usage detected');
    }
  });

  // Health check endpoint
  fastify.get('/health', {
    schema: {
      response: {
        200: Type.Object({
          status: Type.Literal('ok'),
          timestamp: Type.String(),
          uptime: Type.Number(),
          memory: Type.Object({
            heapUsed: Type.String(),
            heapTotal: Type.String(),
            rss: Type.String(),
          }),
          version: Type.String(),
        }),
      },
    },
  }, async (request, reply) => {
    const memUsage = process.memoryUsage();
    
    return reply.send({
      status: 'ok' as const,
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      memory: {
        heapUsed: `${(memUsage.heapUsed / 1024 / 1024).toFixed(2)}MB`,
        heapTotal: `${(memUsage.heapTotal / 1024 / 1024).toFixed(2)}MB`,
        rss: `${(memUsage.rss / 1024 / 1024).toFixed(2)}MB`,
      },
      version: process.env.npm_package_version || '1.0.0',
    });
  });
}

// Extend FastifyRequest interface
declare module 'fastify' {
  interface FastifyRequest {
    startTime: number;
  }
}
```

## Production Deployment

### 1. Production Server Configuration

```typescript
// server.ts
import { app } from './app';

const start = async (): Promise<void> => {
  try {
    // Production optimizations
    if (process.env.NODE_ENV === 'production') {
      // Disable logging in production for performance
      app.log.level = 'error';
      
      // Enable trust proxy for load balancers
      await app.register(require('@fastify/helmet'), {
        contentSecurityPolicy: {
          directives: {
            defaultSrc: ["'self'"],
            styleSrc: ["'self'", "'unsafe-inline'"],
            scriptSrc: ["'self'"],
            imgSrc: ["'self'", "data:", "https:"],
          },
        },
      });
      
      // Rate limiting
      await app.register(require('@fastify/rate-limit'), {
        max: 100,
        timeWindow: '1 minute',
        skipSuccessfulRequests: true,
      });
    }

    // Graceful shutdown
    const signals: NodeJS.Signals[] = ['SIGINT', 'SIGTERM'];
    signals.forEach(signal => {
      process.on(signal, async () => {
        app.log.info(`Received ${signal}, shutting down gracefully`);
        await app.close();
        process.exit(0);
      });
    });

    // Start server
    const host = process.env.HOST || '0.0.0.0';
    const port = parseInt(process.env.PORT || '3000', 10);

    await app.listen({ host, port });
    app.log.info(`🚀 Server listening on ${host}:${port}`);
  } catch (error) {
    app.log.error('Failed to start server:', error);
    process.exit(1);
  }
};

start();
```

### 2. Docker Integration

```dockerfile
# Dockerfile for Fastify application
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM node:18-alpine AS runtime

RUN addgroup -g 1001 -S nodejs && \
    adduser -S fastify -u 1001

WORKDIR /app

COPY --from=builder --chown=fastify:nodejs /app/dist ./dist
COPY --from=builder --chown=fastify:nodejs /app/node_modules ./node_modules
COPY --chown=fastify:nodejs package.json ./

USER fastify

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

CMD ["node", "dist/server.js"]
```

## Conclusion: High-Performance API Development

Fastify represents the pinnacle of Node.js web framework performance, combining exceptional speed with developer-friendly features and first-class TypeScript support. By mastering Fastify's advanced features, you gain the ability to build APIs that handle massive scale while maintaining code quality and developer productivity.

For the most current documentation, performance optimizations, and plugin ecosystem, consult **Context7** and the official Fastify documentation.
