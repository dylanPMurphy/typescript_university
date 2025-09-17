# TypeScript Production Security

This section covers security best practices, authentication, authorization, and production-ready security implementations for TypeScript applications.

## Table of Contents

1. [Security Fundamentals](#security-fundamentals)
2. [Authentication & Authorization](#authentication--authorization)
3. [Input Validation & Sanitization](#input-validation--sanitization)
4. [Data Protection](#data-protection)
5. [API Security](#api-security)
6. [Infrastructure Security](#infrastructure-security)
7. [Monitoring & Logging](#monitoring--logging)
8. [Security Testing](#security-testing)

## Security Fundamentals

### Security Headers

```typescript
// src/middleware/security.ts
import helmet from 'helmet'
import { Request, Response, NextFunction } from 'express'

export const securityHeaders = helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"],
      connectSrc: ["'self'"],
      fontSrc: ["'self'"],
      objectSrc: ["'none'"],
      mediaSrc: ["'self'"],
      frameSrc: ["'none'"],
    },
  },
  crossOriginEmbedderPolicy: false,
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
})

// Custom security middleware
export const additionalSecurity = (req: Request, res: Response, next: NextFunction) => {
  // Remove X-Powered-By header
  res.removeHeader('X-Powered-By')
  
  // Add custom security headers
  res.setHeader('X-Content-Type-Options', 'nosniff')
  res.setHeader('X-Frame-Options', 'DENY')
  res.setHeader('X-XSS-Protection', '1; mode=block')
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin')
  res.setHeader('Permissions-Policy', 'geolocation=(), microphone=(), camera=()')
  
  next()
}
```

### Rate Limiting

```typescript
// src/middleware/rateLimiting.ts
import rateLimit from 'express-rate-limit'
import { Request, Response } from 'express'

// General rate limiting
export const generalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: {
    error: 'Too many requests from this IP, please try again later.',
    retryAfter: '15 minutes'
  },
  standardHeaders: true,
  legacyHeaders: false,
  handler: (req: Request, res: Response) => {
    res.status(429).json({
      error: 'Too many requests from this IP, please try again later.',
      retryAfter: '15 minutes'
    })
  }
})

// Strict rate limiting for auth endpoints
export const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // limit each IP to 5 requests per windowMs
  message: {
    error: 'Too many authentication attempts, please try again later.',
    retryAfter: '15 minutes'
  },
  skipSuccessfulRequests: true
})

// API rate limiting
export const apiLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 60, // limit each IP to 60 requests per minute
  message: {
    error: 'API rate limit exceeded, please try again later.',
    retryAfter: '1 minute'
  }
})
```

### CORS Configuration

```typescript
// src/config/cors.ts
import cors from 'cors'
import { CorsOptions } from 'cors'

const corsOptions: CorsOptions = {
  origin: (origin, callback) => {
    const allowedOrigins = process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000']
    
    // Allow requests with no origin (mobile apps, Postman, etc.)
    if (!origin) return callback(null, true)
    
    if (allowedOrigins.includes(origin)) {
      callback(null, true)
    } else {
      callback(new Error('Not allowed by CORS'))
    }
  },
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
  allowedHeaders: [
    'Origin',
    'X-Requested-With',
    'Content-Type',
    'Accept',
    'Authorization',
    'X-API-Key'
  ],
  exposedHeaders: ['X-Total-Count', 'X-Page-Count'],
  maxAge: 86400 // 24 hours
}

export default cors(corsOptions)
```

## Authentication & Authorization

### JWT Implementation

```typescript
// src/utils/jwt.ts
import jwt from 'jsonwebtoken'
import { promisify } from 'util'

export interface JWTPayload {
  id: string
  email: string
  role: string
  iat?: number
  exp?: number
}

export class JWTService {
  private static readonly SECRET = process.env.JWT_SECRET!
  private static readonly EXPIRES_IN = process.env.JWT_EXPIRES_IN || '7d'
  private static readonly REFRESH_EXPIRES_IN = process.env.JWT_REFRESH_EXPIRES_IN || '30d'

  static async sign(payload: Omit<JWTPayload, 'iat' | 'exp'>): Promise<string> {
    return jwt.sign(payload, this.SECRET, { expiresIn: this.EXPIRES_IN })
  }

  static async signRefresh(payload: Omit<JWTPayload, 'iat' | 'exp'>): Promise<string> {
    return jwt.sign(payload, this.SECRET, { expiresIn: this.REFRESH_EXPIRES_IN })
  }

  static async verify(token: string): Promise<JWTPayload> {
    const verifyAsync = promisify(jwt.verify) as (token: string, secret: string) => Promise<JWTPayload>
    return verifyAsync(token, this.SECRET)
  }

  static async verifyRefresh(token: string): Promise<JWTPayload> {
    const verifyAsync = promisify(jwt.verify) as (token: string, secret: string) => Promise<JWTPayload>
    return verifyAsync(token, this.SECRET)
  }

  static getExpirationTime(token: string): Date | null {
    try {
      const decoded = jwt.decode(token) as JWTPayload
      return decoded.exp ? new Date(decoded.exp * 1000) : null
    } catch {
      return null
    }
  }
}
```

### Password Security

```typescript
// src/utils/password.ts
import bcrypt from 'bcryptjs'
import crypto from 'crypto'

export class PasswordService {
  private static readonly SALT_ROUNDS = 12

  static async hash(password: string): Promise<string> {
    return bcrypt.hash(password, this.SALT_ROUNDS)
  }

  static async compare(password: string, hashedPassword: string): Promise<boolean> {
    return bcrypt.compare(password, hashedPassword)
  }

  static generateRandomPassword(length: number = 16): string {
    const charset = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*'
    let password = ''
    
    for (let i = 0; i < length; i++) {
      password += charset.charAt(Math.floor(Math.random() * charset.length))
    }
    
    return password
  }

  static validatePasswordStrength(password: string): {
    isValid: boolean
    errors: string[]
  } {
    const errors: string[] = []
    
    if (password.length < 8) {
      errors.push('Password must be at least 8 characters long')
    }
    
    if (!/[A-Z]/.test(password)) {
      errors.push('Password must contain at least one uppercase letter')
    }
    
    if (!/[a-z]/.test(password)) {
      errors.push('Password must contain at least one lowercase letter')
    }
    
    if (!/\d/.test(password)) {
      errors.push('Password must contain at least one number')
    }
    
    if (!/[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/.test(password)) {
      errors.push('Password must contain at least one special character')
    }
    
    return {
      isValid: errors.length === 0,
      errors
    }
  }
}
```

### Role-Based Access Control

```typescript
// src/middleware/rbac.ts
import { Request, Response, NextFunction } from 'express'

export interface AuthenticatedRequest extends Request {
  user?: {
    id: string
    email: string
    role: string
    permissions: string[]
  }
}

export const requireAuth = (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
  if (!req.user) {
    return res.status(401).json({
      error: 'Authentication required',
      code: 'AUTH_REQUIRED'
    })
  }
  next()
}

export const requireRole = (roles: string[]) => {
  return (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
    if (!req.user) {
      return res.status(401).json({
        error: 'Authentication required',
        code: 'AUTH_REQUIRED'
      })
    }

    if (!roles.includes(req.user.role)) {
      return res.status(403).json({
        error: 'Insufficient permissions',
        code: 'INSUFFICIENT_PERMISSIONS'
      })
    }

    next()
  }
}

export const requirePermission = (permission: string) => {
  return (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
    if (!req.user) {
      return res.status(401).json({
        error: 'Authentication required',
        code: 'AUTH_REQUIRED'
      })
    }

    if (!req.user.permissions.includes(permission)) {
      return res.status(403).json({
        error: 'Insufficient permissions',
        code: 'INSUFFICIENT_PERMISSIONS'
      })
    }

    next()
  }
}

// Resource-based authorization
export const requireOwnership = (resourceIdParam: string = 'id') => {
  return (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
    if (!req.user) {
      return res.status(401).json({
        error: 'Authentication required',
        code: 'AUTH_REQUIRED'
      })
    }

    const resourceId = req.params[resourceIdParam]
    
    // Admin can access any resource
    if (req.user.role === 'admin') {
      return next()
    }

    // Check if user owns the resource
    if (req.user.id !== resourceId) {
      return res.status(403).json({
        error: 'Access denied. You can only access your own resources.',
        code: 'ACCESS_DENIED'
      })
    }

    next()
  }
}
```

### Session Management

```typescript
// src/services/sessionService.ts
import { JWTService } from '../utils/jwt'
import { User } from '../models/User'

export interface SessionData {
  id: string
  userId: string
  token: string
  refreshToken: string
  expiresAt: Date
  createdAt: Date
  lastAccessedAt: Date
  ipAddress: string
  userAgent: string
}

export class SessionService {
  private static sessions = new Map<string, SessionData>()

  static async createSession(
    user: User,
    ipAddress: string,
    userAgent: string
  ): Promise<{ token: string; refreshToken: string }> {
    const token = await JWTService.sign({
      id: user.id,
      email: user.email,
      role: user.role
    })

    const refreshToken = await JWTService.signRefresh({
      id: user.id,
      email: user.email,
      role: user.role
    })

    const sessionId = crypto.randomUUID()
    const expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000) // 7 days

    const session: SessionData = {
      id: sessionId,
      userId: user.id,
      token,
      refreshToken,
      expiresAt,
      createdAt: new Date(),
      lastAccessedAt: new Date(),
      ipAddress,
      userAgent
    }

    this.sessions.set(sessionId, session)

    return { token, refreshToken }
  }

  static async validateSession(token: string): Promise<SessionData | null> {
    try {
      const payload = await JWTService.verify(token)
      
      // Find session by user ID
      const session = Array.from(this.sessions.values())
        .find(s => s.userId === payload.id && s.token === token)

      if (!session || session.expiresAt < new Date()) {
        return null
      }

      // Update last accessed time
      session.lastAccessedAt = new Date()
      
      return session
    } catch {
      return null
    }
  }

  static async refreshSession(refreshToken: string): Promise<{ token: string; refreshToken: string } | null> {
    try {
      const payload = await JWTService.verifyRefresh(refreshToken)
      
      // Find session by refresh token
      const session = Array.from(this.sessions.values())
        .find(s => s.refreshToken === refreshToken)

      if (!session || session.expiresAt < new Date()) {
        return null
      }

      // Generate new tokens
      const newToken = await JWTService.sign({
        id: payload.id,
        email: payload.email,
        role: payload.role
      })

      const newRefreshToken = await JWTService.signRefresh({
        id: payload.id,
        email: payload.email,
        role: payload.role
      })

      // Update session
      session.token = newToken
      session.refreshToken = newRefreshToken
      session.lastAccessedAt = new Date()

      return { token: newToken, refreshToken: newRefreshToken }
    } catch {
      return null
    }
  }

  static async revokeSession(sessionId: string): Promise<boolean> {
    return this.sessions.delete(sessionId)
  }

  static async revokeAllUserSessions(userId: string): Promise<number> {
    let revokedCount = 0
    
    for (const [sessionId, session] of this.sessions.entries()) {
      if (session.userId === userId) {
        this.sessions.delete(sessionId)
        revokedCount++
      }
    }
    
    return revokedCount
  }
}
```

## Input Validation & Sanitization

### Input Validation

```typescript
// src/validation/schemas.ts
import Joi from 'joi'

export const userSchemas = {
  create: Joi.object({
    name: Joi.string().min(2).max(50).required(),
    email: Joi.string().email().required(),
    password: Joi.string().min(8).pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/).required(),
    role: Joi.string().valid('user', 'admin', 'moderator').default('user')
  }),

  update: Joi.object({
    name: Joi.string().min(2).max(50),
    email: Joi.string().email(),
    role: Joi.string().valid('user', 'admin', 'moderator')
  }).min(1),

  login: Joi.object({
    email: Joi.string().email().required(),
    password: Joi.string().required()
  })
}

export const postSchemas = {
  create: Joi.object({
    title: Joi.string().min(5).max(200).required(),
    content: Joi.string().min(10).max(10000).required(),
    categoryId: Joi.string().uuid().required(),
    tags: Joi.array().items(Joi.string().min(2).max(30)).max(10)
  }),

  update: Joi.object({
    title: Joi.string().min(5).max(200),
    content: Joi.string().min(10).max(10000),
    categoryId: Joi.string().uuid(),
    tags: Joi.array().items(Joi.string().min(2).max(30)).max(10)
  }).min(1)
}

export const querySchemas = {
  pagination: Joi.object({
    page: Joi.number().integer().min(1).default(1),
    limit: Joi.number().integer().min(1).max(100).default(10),
    sort: Joi.string().valid('createdAt', 'updatedAt', 'name', 'email').default('createdAt'),
    order: Joi.string().valid('asc', 'desc').default('desc')
  }),

  search: Joi.object({
    q: Joi.string().min(1).max(100),
    category: Joi.string().uuid(),
    tags: Joi.array().items(Joi.string().min(2).max(30))
  })
}
```

### Input Sanitization

```typescript
// src/middleware/sanitization.ts
import { Request, Response, NextFunction } from 'express'
import DOMPurify from 'isomorphic-dompurify'
import validator from 'validator'

export const sanitizeInput = (req: Request, res: Response, next: NextFunction) => {
  const sanitizeObject = (obj: any): any => {
    if (typeof obj === 'string') {
      // Remove potentially dangerous characters
      return DOMPurify.sanitize(obj, { 
        ALLOWED_TAGS: [],
        ALLOWED_ATTR: []
      }).trim()
    }
    
    if (Array.isArray(obj)) {
      return obj.map(sanitizeObject)
    }
    
    if (obj && typeof obj === 'object') {
      const sanitized: any = {}
      for (const key in obj) {
        if (obj.hasOwnProperty(key)) {
          sanitized[key] = sanitizeObject(obj[key])
        }
      }
      return sanitized
    }
    
    return obj
  }

  // Sanitize body, query, and params
  if (req.body) {
    req.body = sanitizeObject(req.body)
  }
  
  if (req.query) {
    req.query = sanitizeObject(req.query)
  }
  
  if (req.params) {
    req.params = sanitizeObject(req.params)
  }

  next()
}

export const validateEmail = (req: Request, res: Response, next: NextFunction) => {
  if (req.body.email && !validator.isEmail(req.body.email)) {
    return res.status(400).json({
      error: 'Invalid email format',
      code: 'INVALID_EMAIL'
    })
  }
  next()
}

export const validateURL = (req: Request, res: Response, next: NextFunction) => {
  if (req.body.website && !validator.isURL(req.body.website)) {
    return res.status(400).json({
      error: 'Invalid URL format',
      code: 'INVALID_URL'
    })
  }
  next()
}
```

### SQL Injection Prevention

```typescript
// src/utils/database.ts
import { Pool } from 'pg'

export class DatabaseService {
  private pool: Pool

  constructor() {
    this.pool = new Pool({
      connectionString: process.env.DATABASE_URL,
      ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false
    })
  }

  // Use parameterized queries to prevent SQL injection
  async query(text: string, params: any[] = []) {
    const start = Date.now()
    try {
      const result = await this.pool.query(text, params)
      const duration = Date.now() - start
      console.log('Executed query', { text, duration, rows: result.rowCount })
      return result
    } catch (error) {
      console.error('Database query error', { text, error })
      throw error
    }
  }

  // Safe user lookup
  async getUserById(id: string) {
    const query = 'SELECT id, name, email, role FROM users WHERE id = $1'
    const result = await this.query(query, [id])
    return result.rows[0]
  }

  // Safe user search
  async searchUsers(searchTerm: string, limit: number = 10) {
    const query = `
      SELECT id, name, email, role 
      FROM users 
      WHERE name ILIKE $1 OR email ILIKE $1 
      LIMIT $2
    `
    const result = await this.query(query, [`%${searchTerm}%`, limit])
    return result.rows
  }

  // Safe pagination
  async getUsersPaginated(page: number, limit: number) {
    const offset = (page - 1) * limit
    const query = `
      SELECT id, name, email, role 
      FROM users 
      ORDER BY created_at DESC 
      LIMIT $1 OFFSET $2
    `
    const result = await this.query(query, [limit, offset])
    return result.rows
  }
}
```

## Data Protection

### Encryption

```typescript
// src/utils/encryption.ts
import crypto from 'crypto'

export class EncryptionService {
  private static readonly ALGORITHM = 'aes-256-gcm'
  private static readonly KEY = crypto.scryptSync(process.env.ENCRYPTION_KEY!, 'salt', 32)

  static encrypt(text: string): { encrypted: string; iv: string; tag: string } {
    const iv = crypto.randomBytes(16)
    const cipher = crypto.createCipher(this.ALGORITHM, this.KEY)
    cipher.setAAD(Buffer.from('additional data'))
    
    let encrypted = cipher.update(text, 'utf8', 'hex')
    encrypted += cipher.final('hex')
    
    const tag = cipher.getAuthTag()
    
    return {
      encrypted,
      iv: iv.toString('hex'),
      tag: tag.toString('hex')
    }
  }

  static decrypt(encrypted: string, iv: string, tag: string): string {
    const decipher = crypto.createDecipher(this.ALGORITHM, this.KEY)
    decipher.setAAD(Buffer.from('additional data'))
    decipher.setAuthTag(Buffer.from(tag, 'hex'))
    
    let decrypted = decipher.update(encrypted, 'hex', 'utf8')
    decrypted += decipher.final('utf8')
    
    return decrypted
  }

  static hash(text: string): string {
    return crypto.createHash('sha256').update(text).digest('hex')
  }

  static generateRandomBytes(length: number): string {
    return crypto.randomBytes(length).toString('hex')
  }
}
```

### Data Masking

```typescript
// src/utils/dataMasking.ts
export class DataMaskingService {
  static maskEmail(email: string): string {
    const [localPart, domain] = email.split('@')
    if (localPart.length <= 2) {
      return `${localPart[0]}*@${domain}`
    }
    return `${localPart[0]}${'*'.repeat(localPart.length - 2)}${localPart[localPart.length - 1]}@${domain}`
  }

  static maskPhone(phone: string): string {
    if (phone.length < 4) return phone
    return phone.slice(0, -4).replace(/\d/g, '*') + phone.slice(-4)
  }

  static maskCreditCard(cardNumber: string): string {
    if (cardNumber.length < 4) return cardNumber
    return '****-****-****-' + cardNumber.slice(-4)
  }

  static maskSSN(ssn: string): string {
    if (ssn.length !== 9) return ssn
    return '***-**-' + ssn.slice(-4)
  }

  static maskSensitiveData(data: any, fields: string[]): any {
    if (typeof data !== 'object' || data === null) return data
    
    const masked = { ...data }
    
    for (const field of fields) {
      if (masked[field]) {
        if (field.includes('email')) {
          masked[field] = this.maskEmail(masked[field])
        } else if (field.includes('phone')) {
          masked[field] = this.maskPhone(masked[field])
        } else if (field.includes('card')) {
          masked[field] = this.maskCreditCard(masked[field])
        } else if (field.includes('ssn')) {
          masked[field] = this.maskSSN(masked[field])
        } else {
          masked[field] = '***'
        }
      }
    }
    
    return masked
  }
}
```

## API Security

### API Key Authentication

```typescript
// src/middleware/apiKeyAuth.ts
import { Request, Response, NextFunction } from 'express'
import crypto from 'crypto'

export interface APIKeyRequest extends Request {
  apiKey?: {
    id: string
    name: string
    permissions: string[]
    rateLimit: number
  }
}

export const apiKeyAuth = (req: APIKeyRequest, res: Response, next: NextFunction) => {
  const apiKey = req.header('X-API-Key')
  
  if (!apiKey) {
    return res.status(401).json({
      error: 'API key required',
      code: 'API_KEY_REQUIRED'
    })
  }

  // Validate API key format
  if (!/^[a-f0-9]{32}$/.test(apiKey)) {
    return res.status(401).json({
      error: 'Invalid API key format',
      code: 'INVALID_API_KEY_FORMAT'
    })
  }

  // In a real application, you would look up the API key in the database
  const apiKeyData = validateAPIKey(apiKey)
  
  if (!apiKeyData) {
    return res.status(401).json({
      error: 'Invalid API key',
      code: 'INVALID_API_KEY'
    })
  }

  req.apiKey = apiKeyData
  next()
}

function validateAPIKey(apiKey: string): any {
  // This would typically query a database
  // For demo purposes, we'll use a simple in-memory store
  const validKeys = new Map([
    ['a1b2c3d4e5f6789012345678901234ab', {
      id: 'key-1',
      name: 'Mobile App',
      permissions: ['read:users', 'read:posts'],
      rateLimit: 1000
    }],
    ['b2c3d4e5f6789012345678901234abc', {
      id: 'key-2',
      name: 'Admin Panel',
      permissions: ['*'],
      rateLimit: 10000
    }]
  ])

  return validKeys.get(apiKey)
}
```

### Request Signing

```typescript
// src/middleware/requestSigning.ts
import { Request, Response, NextFunction } from 'express'
import crypto from 'crypto'

export const verifyRequestSignature = (req: Request, res: Response, next: NextFunction) => {
  const signature = req.header('X-Signature')
  const timestamp = req.header('X-Timestamp')
  
  if (!signature || !timestamp) {
    return res.status(401).json({
      error: 'Request signature required',
      code: 'SIGNATURE_REQUIRED'
    })
  }

  // Check timestamp to prevent replay attacks
  const now = Date.now()
  const requestTime = parseInt(timestamp)
  const timeDiff = Math.abs(now - requestTime)
  
  if (timeDiff > 300000) { // 5 minutes
    return res.status(401).json({
      error: 'Request timestamp too old',
      code: 'TIMESTAMP_TOO_OLD'
    })
  }

  // Verify signature
  const expectedSignature = generateSignature(req, timestamp)
  
  if (!crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expectedSignature))) {
    return res.status(401).json({
      error: 'Invalid request signature',
      code: 'INVALID_SIGNATURE'
    })
  }

  next()
}

function generateSignature(req: Request, timestamp: string): string {
  const secret = process.env.REQUEST_SIGNING_SECRET!
  const method = req.method
  const path = req.originalUrl
  const body = JSON.stringify(req.body)
  
  const payload = `${method}${path}${body}${timestamp}`
  return crypto.createHmac('sha256', secret).update(payload).digest('hex')
}
```

## Infrastructure Security

### Environment Security

```typescript
// src/config/security.ts
import dotenv from 'dotenv'
import { z } from 'zod'

dotenv.config()

const securitySchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']),
  PORT: z.string().transform(Number),
  JWT_SECRET: z.string().min(32),
  JWT_EXPIRES_IN: z.string().default('7d'),
  ENCRYPTION_KEY: z.string().min(32),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url().optional(),
  ALLOWED_ORIGINS: z.string().transform(str => str.split(',')),
  RATE_LIMIT_WINDOW_MS: z.string().transform(Number).default('900000'),
  RATE_LIMIT_MAX: z.string().transform(Number).default('100'),
  LOG_LEVEL: z.enum(['error', 'warn', 'info', 'debug']).default('info'),
  SENTRY_DSN: z.string().url().optional(),
  CORS_ORIGIN: z.string().optional()
})

export const securityConfig = securitySchema.parse(process.env)

// Validate required environment variables
export const validateEnvironment = () => {
  const requiredVars = [
    'JWT_SECRET',
    'ENCRYPTION_KEY',
    'DATABASE_URL'
  ]

  const missing = requiredVars.filter(varName => !process.env[varName])
  
  if (missing.length > 0) {
    throw new Error(`Missing required environment variables: ${missing.join(', ')}`)
  }
}
```

### Security Headers Middleware

```typescript
// src/middleware/securityHeaders.ts
import { Request, Response, NextFunction } from 'express'

export const securityHeaders = (req: Request, res: Response, next: NextFunction) => {
  // Remove server information
  res.removeHeader('X-Powered-By')
  
  // Prevent MIME type sniffing
  res.setHeader('X-Content-Type-Options', 'nosniff')
  
  // Prevent clickjacking
  res.setHeader('X-Frame-Options', 'DENY')
  
  // XSS Protection
  res.setHeader('X-XSS-Protection', '1; mode=block')
  
  // Referrer Policy
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin')
  
  // Permissions Policy
  res.setHeader('Permissions-Policy', 'geolocation=(), microphone=(), camera=()')
  
  // Content Security Policy
  res.setHeader('Content-Security-Policy', [
    "default-src 'self'",
    "script-src 'self' 'unsafe-inline'",
    "style-src 'self' 'unsafe-inline'",
    "img-src 'self' data: https:",
    "font-src 'self'",
    "connect-src 'self'",
    "frame-ancestors 'none'",
    "base-uri 'self'",
    "form-action 'self'"
  ].join('; '))
  
  // Strict Transport Security
  if (req.secure || req.header('x-forwarded-proto') === 'https') {
    res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains; preload')
  }
  
  next()
}
```

## Monitoring & Logging

### Security Logging

```typescript
// src/utils/securityLogger.ts
import winston from 'winston'

const securityLogger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/security.log' }),
    new winston.transports.Console({
      format: winston.format.simple()
    })
  ]
})

export class SecurityLogger {
  static logAuthAttempt(email: string, success: boolean, ip: string, userAgent: string) {
    securityLogger.info('Authentication attempt', {
      email,
      success,
      ip,
      userAgent,
      timestamp: new Date().toISOString()
    })
  }

  static logSuspiciousActivity(activity: string, details: any, ip: string) {
    securityLogger.warn('Suspicious activity detected', {
      activity,
      details,
      ip,
      timestamp: new Date().toISOString()
    })
  }

  static logSecurityEvent(event: string, details: any, severity: 'low' | 'medium' | 'high' | 'critical') {
    securityLogger.log(severity === 'critical' ? 'error' : 'warn', 'Security event', {
      event,
      details,
      severity,
      timestamp: new Date().toISOString()
    })
  }

  static logDataAccess(userId: string, resource: string, action: string, ip: string) {
    securityLogger.info('Data access', {
      userId,
      resource,
      action,
      ip,
      timestamp: new Date().toISOString()
    })
  }
}
```

### Intrusion Detection

```typescript
// src/middleware/intrusionDetection.ts
import { Request, Response, NextFunction } from 'express'
import { SecurityLogger } from '../utils/securityLogger'

interface SuspiciousActivity {
  ip: string
  count: number
  lastSeen: Date
  activities: string[]
}

class IntrusionDetectionService {
  private static suspiciousIPs = new Map<string, SuspiciousActivity>()
  private static readonly THRESHOLD = 10
  private static readonly WINDOW_MS = 15 * 60 * 1000 // 15 minutes

  static detectSuspiciousActivity(req: Request, res: Response, next: NextFunction) {
    const ip = req.ip || req.connection.remoteAddress || 'unknown'
    const userAgent = req.get('User-Agent') || 'unknown'
    const path = req.path
    const method = req.method

    // Check for common attack patterns
    const suspiciousPatterns = [
      /\.\.\//, // Directory traversal
      /<script/i, // XSS attempts
      /union\s+select/i, // SQL injection
      /eval\s*\(/i, // Code injection
      /javascript:/i, // JavaScript injection
      /on\w+\s*=/i // Event handler injection
    ]

    const isSuspicious = suspiciousPatterns.some(pattern => 
      pattern.test(path) || pattern.test(userAgent) || pattern.test(JSON.stringify(req.body))
    )

    if (isSuspicious) {
      this.recordSuspiciousActivity(ip, `Suspicious pattern detected: ${path}`, userAgent)
    }

    // Check for rapid requests
    this.checkRateLimit(ip, method, path)

    next()
  }

  private static recordSuspiciousActivity(ip: string, activity: string, userAgent: string) {
    const now = new Date()
    const existing = this.suspiciousIPs.get(ip)

    if (existing) {
      existing.count++
      existing.lastSeen = now
      existing.activities.push(activity)
    } else {
      this.suspiciousIPs.set(ip, {
        ip,
        count: 1,
        lastSeen: now,
        activities: [activity]
      })
    }

    SecurityLogger.logSuspiciousActivity(activity, { ip, userAgent }, 'medium')
  }

  private static checkRateLimit(ip: string, method: string, path: string) {
    const now = new Date()
    const existing = this.suspiciousIPs.get(ip)

    if (existing) {
      const timeDiff = now.getTime() - existing.lastSeen.getTime()
      
      if (timeDiff < this.WINDOW_MS && existing.count > this.THRESHOLD) {
        SecurityLogger.logSuspiciousActivity('Rate limit exceeded', { 
          ip, 
          count: existing.count,
          method,
          path 
        }, 'high')
        
        // Block IP for 1 hour
        existing.lastSeen = new Date(now.getTime() + 60 * 60 * 1000)
      }
    }
  }

  static isIPBlocked(ip: string): boolean {
    const existing = this.suspiciousIPs.get(ip)
    if (!existing) return false

    const now = new Date()
    const timeDiff = now.getTime() - existing.lastSeen.getTime()
    
    return timeDiff < 60 * 60 * 1000 && existing.count > this.THRESHOLD
  }
}

export const intrusionDetection = IntrusionDetectionService.detectSuspiciousActivity
```

## Security Testing

### Security Test Suite

```typescript
// src/tests/security.test.ts
import request from 'supertest'
import app from '../app'

describe('Security Tests', () => {
  describe('Authentication Security', () => {
    it('should reject requests without authentication', async () => {
      const response = await request(app)
        .get('/api/users')
        .expect(401)

      expect(response.body.error).toBe('Authentication required')
    })

    it('should reject invalid JWT tokens', async () => {
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', 'Bearer invalid-token')
        .expect(401)

      expect(response.body.error).toBe('Invalid token')
    })

    it('should reject expired JWT tokens', async () => {
      const expiredToken = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'
      
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${expiredToken}`)
        .expect(401)

      expect(response.body.error).toBe('Token expired')
    })
  })

  describe('Input Validation Security', () => {
    it('should reject SQL injection attempts', async () => {
      const response = await request(app)
        .get('/api/users')
        .query({ search: "'; DROP TABLE users; --" })
        .expect(400)

      expect(response.body.error).toBe('Invalid input')
    })

    it('should reject XSS attempts', async () => {
      const response = await request(app)
        .post('/api/users')
        .send({
          name: '<script>alert("xss")</script>',
          email: 'test@example.com',
          password: 'password123'
        })
        .expect(400)

      expect(response.body.error).toBe('Invalid input')
    })

    it('should reject directory traversal attempts', async () => {
      const response = await request(app)
        .get('/api/files/../../../etc/passwd')
        .expect(400)

      expect(response.body.error).toBe('Invalid path')
    })
  })

  describe('Rate Limiting Security', () => {
    it('should enforce rate limits', async () => {
      const promises = Array(101).fill(null).map(() =>
        request(app).get('/api/public')
      )

      const responses = await Promise.all(promises)
      const rateLimitedResponses = responses.filter(r => r.status === 429)

      expect(rateLimitedResponses.length).toBeGreaterThan(0)
    })
  })

  describe('CORS Security', () => {
    it('should reject requests from unauthorized origins', async () => {
      const response = await request(app)
        .get('/api/users')
        .set('Origin', 'https://malicious-site.com')
        .expect(403)

      expect(response.body.error).toBe('Not allowed by CORS')
    })
  })
})
```

## Exercises

1. **Implement OAuth2**: Build OAuth2 authentication with Google, GitHub, and Microsoft.

2. **Create a Security Dashboard**: Build a dashboard to monitor security events and suspicious activities.

3. **Implement Two-Factor Authentication**: Add 2FA using TOTP (Time-based One-Time Password).

4. **Build a Security Audit System**: Create a system to audit user actions and data access.

5. **Implement Data Encryption**: Add field-level encryption for sensitive data.

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)
- [Express.js Security](https://expressjs.com/en/advanced/best-practice-security.html)
- [JWT Security Best Practices](https://tools.ietf.org/html/rfc8725)


---

## 🎓 Lesson

For a detailed, graduate-level lesson on a Proactive Approach to Application Security, please see the [**A Proactive Approach to Application Security Lesson**](./LESSON.md).
