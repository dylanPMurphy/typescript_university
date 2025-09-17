# Express.js with TypeScript

This section covers building RESTful APIs and web applications with Express.js and TypeScript, including middleware, routing, and best practices.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Basic Server Setup](#basic-server-setup)
3. [Middleware](#middleware)
4. [Routing](#routing)
5. [Error Handling](#error-handling)
6. [Authentication](#authentication)
7. [Database Integration](#database-integration)
8. [Testing](#testing)
9. [Best Practices](#best-practices)

## Getting Started

### Installation

```bash
# Install Express and TypeScript dependencies
npm install express
npm install -D @types/express @types/node typescript ts-node nodemon

# Install additional middleware
npm install cors helmet morgan compression
npm install -D @types/cors @types/morgan @types/compression

# Install validation and parsing
npm install joi express-validator
npm install -D @types/express-validator
```

### Basic Configuration

```json
// package.json
{
  "name": "express-typescript-api",
  "version": "1.0.0",
  "scripts": {
    "start": "node dist/index.js",
    "dev": "nodemon src/index.ts",
    "build": "tsc",
    "test": "jest"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "morgan": "^1.10.0",
    "compression": "^1.7.4"
  },
  "devDependencies": {
    "@types/express": "^4.17.17",
    "@types/cors": "^2.8.13",
    "@types/morgan": "^1.9.4",
    "@types/compression": "^1.7.2",
    "@types/node": "^20.4.2",
    "typescript": "^5.1.6",
    "ts-node": "^10.9.1",
    "nodemon": "^3.0.1"
  }
}
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## Basic Server Setup

### Simple Express Server

```typescript
// src/index.ts
import express from 'express'
import cors from 'cors'
import helmet from 'helmet'
import morgan from 'morgan'
import compression from 'compression'

const app = express()
const PORT = process.env.PORT || 3000

// Middleware
app.use(helmet())
app.use(cors())
app.use(compression())
app.use(morgan('combined'))
app.use(express.json())
app.use(express.urlencoded({ extended: true }))

// Routes
app.get('/', (req, res) => {
  res.json({ message: 'Hello World!' })
})

app.get('/health', (req, res) => {
  res.json({ status: 'OK', timestamp: new Date().toISOString() })
})

// Error handling
app.use((err: Error, req: express.Request, res: express.Response, next: express.NextFunction) => {
  console.error(err.stack)
  res.status(500).json({ error: 'Something went wrong!' })
})

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({ error: 'Route not found' })
})

app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`)
})
```

### Advanced Server Setup

```typescript
// src/app.ts
import express from 'express'
import cors from 'cors'
import helmet from 'helmet'
import morgan from 'morgan'
import compression from 'compression'
import rateLimit from 'express-rate-limit'
import { errorHandler } from './middleware/errorHandler'
import { notFoundHandler } from './middleware/notFoundHandler'
import { requestLogger } from './middleware/requestLogger'
import apiRoutes from './routes/api'

const app = express()

// Security middleware
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"],
    },
  },
}))

// CORS configuration
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization']
}))

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP, please try again later.'
})
app.use(limiter)

// Compression
app.use(compression())

// Logging
app.use(morgan('combined'))
app.use(requestLogger)

// Body parsing
app.use(express.json({ limit: '10mb' }))
app.use(express.urlencoded({ extended: true, limit: '10mb' }))

// Routes
app.use('/api', apiRoutes)

// Health check
app.get('/health', (req, res) => {
  res.json({ 
    status: 'OK', 
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage()
  })
})

// Error handling
app.use(notFoundHandler)
app.use(errorHandler)

export default app
```

## Middleware

### Custom Middleware

```typescript
// src/middleware/requestLogger.ts
import { Request, Response, NextFunction } from 'express'

export const requestLogger = (req: Request, res: Response, next: NextFunction) => {
  const start = Date.now()
  
  res.on('finish', () => {
    const duration = Date.now() - start
    console.log(`${req.method} ${req.originalUrl} - ${res.statusCode} - ${duration}ms`)
  })
  
  next()
}

// src/middleware/validateRequest.ts
import { Request, Response, NextFunction } from 'express'
import { validationResult } from 'express-validator'

export const validateRequest = (req: Request, res: Response, next: NextFunction) => {
  const errors = validationResult(req)
  
  if (!errors.isEmpty()) {
    return res.status(400).json({
      error: 'Validation failed',
      details: errors.array()
    })
  }
  
  next()
}

// src/middleware/authenticate.ts
import { Request, Response, NextFunction } from 'express'
import jwt from 'jsonwebtoken'

interface AuthenticatedRequest extends Request {
  user?: {
    id: string
    email: string
    role: string
  }
}

export const authenticate = (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
  const token = req.header('Authorization')?.replace('Bearer ', '')
  
  if (!token) {
    return res.status(401).json({ error: 'Access denied. No token provided.' })
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any
    req.user = decoded
    next()
  } catch (error) {
    res.status(400).json({ error: 'Invalid token.' })
  }
}

// src/middleware/authorize.ts
export const authorize = (roles: string[]) => {
  return (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Access denied. User not authenticated.' })
    }
    
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Access denied. Insufficient permissions.' })
    }
    
    next()
  }
}
```

### Error Handling Middleware

```typescript
// src/middleware/errorHandler.ts
import { Request, Response, NextFunction } from 'express'

export interface AppError extends Error {
  statusCode?: number
  isOperational?: boolean
}

export const errorHandler = (
  err: AppError,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  let error = { ...err }
  error.message = err.message

  // Log error
  console.error(err)

  // Mongoose bad ObjectId
  if (err.name === 'CastError') {
    const message = 'Resource not found'
    error = new Error(message) as AppError
    error.statusCode = 404
  }

  // Mongoose duplicate key
  if (err.name === 'MongoError' && (err as any).code === 11000) {
    const message = 'Duplicate field value entered'
    error = new Error(message) as AppError
    error.statusCode = 400
  }

  // Mongoose validation error
  if (err.name === 'ValidationError') {
    const message = Object.values((err as any).errors).map((val: any) => val.message).join(', ')
    error = new Error(message) as AppError
    error.statusCode = 400
  }

  res.status(error.statusCode || 500).json({
    success: false,
    error: error.message || 'Server Error'
  })
}

// src/middleware/notFoundHandler.ts
import { Request, Response, NextFunction } from 'express'

export const notFoundHandler = (req: Request, res: Response, next: NextFunction) => {
  const error = new Error(`Not Found - ${req.originalUrl}`) as AppError
  error.statusCode = 404
  next(error)
}
```

## Routing

### Basic Routes

```typescript
// src/routes/api.ts
import express from 'express'
import userRoutes from './users'
import postRoutes from './posts'
import authRoutes from './auth'

const router = express.Router()

router.use('/auth', authRoutes)
router.use('/users', userRoutes)
router.use('/posts', postRoutes)

export default router

// src/routes/users.ts
import express from 'express'
import { body, param, query } from 'express-validator'
import { validateRequest } from '../middleware/validateRequest'
import { authenticate } from '../middleware/authenticate'
import { authorize } from '../middleware/authorize'
import { UserController } from '../controllers/UserController'

const router = express.Router()
const userController = new UserController()

// Validation rules
const createUserValidation = [
  body('name').notEmpty().withMessage('Name is required'),
  body('email').isEmail().withMessage('Valid email is required'),
  body('password').isLength({ min: 6 }).withMessage('Password must be at least 6 characters')
]

const updateUserValidation = [
  param('id').isMongoId().withMessage('Valid user ID is required'),
  body('name').optional().notEmpty().withMessage('Name cannot be empty'),
  body('email').optional().isEmail().withMessage('Valid email is required')
]

const getUserValidation = [
  param('id').isMongoId().withMessage('Valid user ID is required')
]

// Routes
router.get('/', 
  authenticate,
  authorize(['admin']),
  userController.getAllUsers
)

router.get('/:id',
  getUserValidation,
  validateRequest,
  authenticate,
  userController.getUserById
)

router.post('/',
  createUserValidation,
  validateRequest,
  userController.createUser
)

router.put('/:id',
  updateUserValidation,
  validateRequest,
  authenticate,
  userController.updateUser
)

router.delete('/:id',
  getUserValidation,
  validateRequest,
  authenticate,
  authorize(['admin']),
  userController.deleteUser
)

export default router
```

### Advanced Routes

```typescript
// src/routes/posts.ts
import express from 'express'
import { body, param, query } from 'express-validator'
import { validateRequest } from '../middleware/validateRequest'
import { authenticate } from '../middleware/authenticate'
import { PostController } from '../controllers/PostController'

const router = express.Router()
const postController = new PostController()

// Validation rules
const createPostValidation = [
  body('title').notEmpty().withMessage('Title is required'),
  body('content').notEmpty().withMessage('Content is required'),
  body('categoryId').isMongoId().withMessage('Valid category ID is required')
]

const updatePostValidation = [
  param('id').isMongoId().withMessage('Valid post ID is required'),
  body('title').optional().notEmpty().withMessage('Title cannot be empty'),
  body('content').optional().notEmpty().withMessage('Content cannot be empty')
]

const getPostsValidation = [
  query('page').optional().isInt({ min: 1 }).withMessage('Page must be a positive integer'),
  query('limit').optional().isInt({ min: 1, max: 100 }).withMessage('Limit must be between 1 and 100'),
  query('category').optional().isMongoId().withMessage('Valid category ID is required'),
  query('search').optional().isLength({ min: 1 }).withMessage('Search term cannot be empty')
]

// Routes
router.get('/',
  getPostsValidation,
  validateRequest,
  postController.getPosts
)

router.get('/:id',
  [param('id').isMongoId().withMessage('Valid post ID is required')],
  validateRequest,
  postController.getPostById
)

router.post('/',
  createPostValidation,
  validateRequest,
  authenticate,
  postController.createPost
)

router.put('/:id',
  updatePostValidation,
  validateRequest,
  authenticate,
  postController.updatePost
)

router.delete('/:id',
  [param('id').isMongoId().withMessage('Valid post ID is required')],
  validateRequest,
  authenticate,
  postController.deletePost
)

// Nested routes
router.get('/:id/comments',
  [param('id').isMongoId().withMessage('Valid post ID is required')],
  validateRequest,
  postController.getPostComments
)

router.post('/:id/comments',
  [
    param('id').isMongoId().withMessage('Valid post ID is required'),
    body('content').notEmpty().withMessage('Comment content is required')
  ],
  validateRequest,
  authenticate,
  postController.createComment
)

export default router
```

## Controllers

### User Controller

```typescript
// src/controllers/UserController.ts
import { Request, Response, NextFunction } from 'express'
import { UserService } from '../services/UserService'
import { AppError } from '../middleware/errorHandler'

export class UserController {
  private userService = new UserService()

  async getAllUsers(req: Request, res: Response, next: NextFunction) {
    try {
      const { page = 1, limit = 10, search } = req.query
      const users = await this.userService.getAllUsers({
        page: Number(page),
        limit: Number(limit),
        search: search as string
      })
      
      res.json({
        success: true,
        data: users
      })
    } catch (error) {
      next(error)
    }
  }

  async getUserById(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const user = await this.userService.getUserById(id)
      
      if (!user) {
        throw new AppError('User not found', 404)
      }
      
      res.json({
        success: true,
        data: user
      })
    } catch (error) {
      next(error)
    }
  }

  async createUser(req: Request, res: Response, next: NextFunction) {
    try {
      const userData = req.body
      const user = await this.userService.createUser(userData)
      
      res.status(201).json({
        success: true,
        data: user
      })
    } catch (error) {
      next(error)
    }
  }

  async updateUser(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const updateData = req.body
      const user = await this.userService.updateUser(id, updateData)
      
      if (!user) {
        throw new AppError('User not found', 404)
      }
      
      res.json({
        success: true,
        data: user
      })
    } catch (error) {
      next(error)
    }
  }

  async deleteUser(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const deleted = await this.userService.deleteUser(id)
      
      if (!deleted) {
        throw new AppError('User not found', 404)
      }
      
      res.json({
        success: true,
        message: 'User deleted successfully'
      })
    } catch (error) {
      next(error)
    }
  }
}
```

### Post Controller

```typescript
// src/controllers/PostController.ts
import { Request, Response, NextFunction } from 'express'
import { PostService } from '../services/PostService'
import { AppError } from '../middleware/errorHandler'

export class PostController {
  private postService = new PostService()

  async getPosts(req: Request, res: Response, next: NextFunction) {
    try {
      const { page = 1, limit = 10, category, search } = req.query
      const posts = await this.postService.getPosts({
        page: Number(page),
        limit: Number(limit),
        category: category as string,
        search: search as string
      })
      
      res.json({
        success: true,
        data: posts
      })
    } catch (error) {
      next(error)
    }
  }

  async getPostById(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const post = await this.postService.getPostById(id)
      
      if (!post) {
        throw new AppError('Post not found', 404)
      }
      
      res.json({
        success: true,
        data: post
      })
    } catch (error) {
      next(error)
    }
  }

  async createPost(req: Request, res: Response, next: NextFunction) {
    try {
      const postData = {
        ...req.body,
        authorId: req.user?.id
      }
      const post = await this.postService.createPost(postData)
      
      res.status(201).json({
        success: true,
        data: post
      })
    } catch (error) {
      next(error)
    }
  }

  async updatePost(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const updateData = req.body
      const post = await this.postService.updatePost(id, updateData, req.user?.id)
      
      if (!post) {
        throw new AppError('Post not found', 404)
      }
      
      res.json({
        success: true,
        data: post
      })
    } catch (error) {
      next(error)
    }
  }

  async deletePost(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const deleted = await this.postService.deletePost(id, req.user?.id)
      
      if (!deleted) {
        throw new AppError('Post not found', 404)
      }
      
      res.json({
        success: true,
        message: 'Post deleted successfully'
      })
    } catch (error) {
      next(error)
    }
  }

  async getPostComments(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const comments = await this.postService.getPostComments(id)
      
      res.json({
        success: true,
        data: comments
      })
    } catch (error) {
      next(error)
    }
  }

  async createComment(req: Request, res: Response, next: NextFunction) {
    try {
      const { id } = req.params
      const commentData = {
        ...req.body,
        authorId: req.user?.id,
        postId: id
      }
      const comment = await this.postService.createComment(commentData)
      
      res.status(201).json({
        success: true,
        data: comment
      })
    } catch (error) {
      next(error)
    }
  }
}
```

## Services

### User Service

```typescript
// src/services/UserService.ts
import { User } from '../models/User'
import { AppError } from '../middleware/errorHandler'
import bcrypt from 'bcryptjs'
import jwt from 'jsonwebtoken'

export interface CreateUserData {
  name: string
  email: string
  password: string
  role?: string
}

export interface UpdateUserData {
  name?: string
  email?: string
  role?: string
}

export interface GetUsersOptions {
  page: number
  limit: number
  search?: string
}

export class UserService {
  async getAllUsers(options: GetUsersOptions) {
    const { page, limit, search } = options
    const skip = (page - 1) * limit
    
    let query: any = {}
    
    if (search) {
      query = {
        $or: [
          { name: { $regex: search, $options: 'i' } },
          { email: { $regex: search, $options: 'i' } }
        ]
      }
    }
    
    const users = await User.find(query)
      .select('-password')
      .skip(skip)
      .limit(limit)
      .sort({ createdAt: -1 })
    
    const total = await User.countDocuments(query)
    
    return {
      users,
      pagination: {
        page,
        limit,
        total,
        pages: Math.ceil(total / limit)
      }
    }
  }

  async getUserById(id: string) {
    const user = await User.findById(id).select('-password')
    return user
  }

  async createUser(userData: CreateUserData) {
    const { name, email, password, role = 'user' } = userData
    
    // Check if user already exists
    const existingUser = await User.findOne({ email })
    if (existingUser) {
      throw new AppError('User with this email already exists', 400)
    }
    
    // Hash password
    const salt = await bcrypt.genSalt(10)
    const hashedPassword = await bcrypt.hash(password, salt)
    
    // Create user
    const user = new User({
      name,
      email,
      password: hashedPassword,
      role
    })
    
    await user.save()
    
    // Remove password from response
    const userObj = user.toObject()
    delete userObj.password
    
    return userObj
  }

  async updateUser(id: string, updateData: UpdateUserData) {
    const user = await User.findByIdAndUpdate(
      id,
      updateData,
      { new: true, runValidators: true }
    ).select('-password')
    
    return user
  }

  async deleteUser(id: string) {
    const user = await User.findByIdAndDelete(id)
    return !!user
  }

  async authenticateUser(email: string, password: string) {
    const user = await User.findOne({ email })
    
    if (!user) {
      throw new AppError('Invalid credentials', 401)
    }
    
    const isMatch = await bcrypt.compare(password, user.password)
    
    if (!isMatch) {
      throw new AppError('Invalid credentials', 401)
    }
    
    const token = jwt.sign(
      { id: user.id, email: user.email, role: user.role },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    )
    
    return {
      user: {
        id: user.id,
        name: user.name,
        email: user.email,
        role: user.role
      },
      token
    }
  }
}
```

## Authentication

### Auth Routes

```typescript
// src/routes/auth.ts
import express from 'express'
import { body } from 'express-validator'
import { validateRequest } from '../middleware/validateRequest'
import { AuthController } from '../controllers/AuthController'

const router = express.Router()
const authController = new AuthController()

// Validation rules
const registerValidation = [
  body('name').notEmpty().withMessage('Name is required'),
  body('email').isEmail().withMessage('Valid email is required'),
  body('password').isLength({ min: 6 }).withMessage('Password must be at least 6 characters')
]

const loginValidation = [
  body('email').isEmail().withMessage('Valid email is required'),
  body('password').notEmpty().withMessage('Password is required')
]

// Routes
router.post('/register',
  registerValidation,
  validateRequest,
  authController.register
)

router.post('/login',
  loginValidation,
  validateRequest,
  authController.login
)

router.post('/logout',
  authController.logout
)

router.get('/me',
  authController.getCurrentUser
)

export default router
```

### Auth Controller

```typescript
// src/controllers/AuthController.ts
import { Request, Response, NextFunction } from 'express'
import { AuthService } from '../services/AuthService'
import { AppError } from '../middleware/errorHandler'

export class AuthController {
  private authService = new AuthService()

  async register(req: Request, res: Response, next: NextFunction) {
    try {
      const userData = req.body
      const result = await this.authService.register(userData)
      
      res.status(201).json({
        success: true,
        data: result
      })
    } catch (error) {
      next(error)
    }
  }

  async login(req: Request, res: Response, next: NextFunction) {
    try {
      const { email, password } = req.body
      const result = await this.authService.login(email, password)
      
      res.json({
        success: true,
        data: result
      })
    } catch (error) {
      next(error)
    }
  }

  async logout(req: Request, res: Response, next: NextFunction) {
    try {
      // In a real application, you might want to blacklist the token
      res.json({
        success: true,
        message: 'Logged out successfully'
      })
    } catch (error) {
      next(error)
    }
  }

  async getCurrentUser(req: Request, res: Response, next: NextFunction) {
    try {
      const user = req.user
      
      res.json({
        success: true,
        data: user
      })
    } catch (error) {
      next(error)
    }
  }
}
```

## Database Integration

### MongoDB with Mongoose

```typescript
// src/models/User.ts
import mongoose, { Document, Schema } from 'mongoose'

export interface IUser extends Document {
  name: string
  email: string
  password: string
  role: string
  isActive: boolean
  createdAt: Date
  updatedAt: Date
}

const UserSchema = new Schema<IUser>({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true,
    maxlength: [50, 'Name cannot be more than 50 characters']
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    match: [/^\w+([.-]?\w+)*@\w+([.-]?\w+)*(\.\w{2,3})+$/, 'Please enter a valid email']
  },
  password: {
    type: String,
    required: [true, 'Password is required'],
    minlength: [6, 'Password must be at least 6 characters']
  },
  role: {
    type: String,
    enum: ['user', 'admin', 'moderator'],
    default: 'user'
  },
  isActive: {
    type: Boolean,
    default: true
  }
}, {
  timestamps: true
})

export const User = mongoose.model<IUser>('User', UserSchema)
```

### Database Connection

```typescript
// src/config/database.ts
import mongoose from 'mongoose'

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGODB_URI!)
    console.log(`MongoDB Connected: ${conn.connection.host}`)
  } catch (error) {
    console.error('Database connection error:', error)
    process.exit(1)
  }
}

export default connectDB
```

## Testing

### Jest Setup

```typescript
// src/tests/setup.ts
import mongoose from 'mongoose'
import { MongoMemoryServer } from 'mongodb-memory-server'

let mongoServer: MongoMemoryServer

beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create()
  const mongoUri = mongoServer.getUri()
  await mongoose.connect(mongoUri)
})

afterAll(async () => {
  await mongoose.disconnect()
  await mongoServer.stop()
})

afterEach(async () => {
  const collections = mongoose.connection.collections
  for (const key in collections) {
    const collection = collections[key]
    await collection.deleteMany({})
  }
})
```

### API Tests

```typescript
// src/tests/user.test.ts
import request from 'supertest'
import app from '../app'
import { User } from '../models/User'

describe('User API', () => {
  describe('POST /api/users', () => {
    it('should create a new user', async () => {
      const userData = {
        name: 'John Doe',
        email: 'john@example.com',
        password: 'password123'
      }

      const response = await request(app)
        .post('/api/users')
        .send(userData)
        .expect(201)

      expect(response.body.success).toBe(true)
      expect(response.body.data.name).toBe(userData.name)
      expect(response.body.data.email).toBe(userData.email)
      expect(response.body.data.password).toBeUndefined()
    })

    it('should not create user with duplicate email', async () => {
      const userData = {
        name: 'John Doe',
        email: 'john@example.com',
        password: 'password123'
      }

      // Create first user
      await request(app)
        .post('/api/users')
        .send(userData)

      // Try to create second user with same email
      const response = await request(app)
        .post('/api/users')
        .send(userData)
        .expect(400)

      expect(response.body.success).toBe(false)
      expect(response.body.error).toContain('already exists')
    })
  })

  describe('GET /api/users', () => {
    it('should get all users', async () => {
      // Create test users
      await User.create([
        { name: 'User 1', email: 'user1@example.com', password: 'password123' },
        { name: 'User 2', email: 'user2@example.com', password: 'password123' }
      ])

      const response = await request(app)
        .get('/api/users')
        .expect(200)

      expect(response.body.success).toBe(true)
      expect(response.body.data.users).toHaveLength(2)
    })
  })
})
```

## Best Practices

### Environment Configuration

```typescript
// src/config/env.ts
import dotenv from 'dotenv'

dotenv.config()

export const config = {
  port: process.env.PORT || 3000,
  nodeEnv: process.env.NODE_ENV || 'development',
  mongoUri: process.env.MONGODB_URI || 'mongodb://localhost:27017/myapp',
  jwtSecret: process.env.JWT_SECRET || 'your-secret-key',
  jwtExpiresIn: process.env.JWT_EXPIRES_IN || '7d',
  allowedOrigins: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  rateLimitWindowMs: parseInt(process.env.RATE_LIMIT_WINDOW_MS || '900000'), // 15 minutes
  rateLimitMax: parseInt(process.env.RATE_LIMIT_MAX || '100')
}
```

### Logging

```typescript
// src/utils/logger.ts
import winston from 'winston'

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'express-api' },
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' })
  ]
})

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }))
}

export default logger
```

### API Documentation

```typescript
// src/swagger.ts
import swaggerJsdoc from 'swagger-jsdoc'
import swaggerUi from 'swagger-ui-express'

const options = {
  definition: {
    openapi: '3.0.0',
    info: {
      title: 'Express API',
      version: '1.0.0',
      description: 'A simple Express API with TypeScript'
    },
    servers: [
      {
        url: 'http://localhost:3000',
        description: 'Development server'
      }
    ]
  },
  apis: ['./src/routes/*.ts', './src/controllers/*.ts']
}

const specs = swaggerJsdoc(options)

export { specs, swaggerUi }
```

## Exercises

1. **Create a RESTful API**: Build a complete RESTful API with CRUD operations for a blog system.

2. **Implement Authentication**: Add JWT-based authentication with role-based access control.

3. **Build a File Upload System**: Create endpoints for file uploads with validation and storage.

4. **Create a Real-time Chat**: Implement WebSocket-based real-time chat functionality.

5. **Build a Payment Integration**: Integrate with a payment provider like Stripe for handling payments.

## Resources

- [Express.js Documentation](https://expressjs.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Mongoose Documentation](https://mongoosejs.com/docs/)
- [Jest Documentation](https://jestjs.io/docs/getting-started)


---

## 🎓 Lesson

For a detailed, graduate-level lesson on building Scalable APIs with Express.js and TypeScript, please see the [**Building Scalable APIs with Express.js and TypeScript Lesson**](./LESSON.md).
