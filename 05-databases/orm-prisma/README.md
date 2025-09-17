# Prisma ORM with TypeScript

This section covers using Prisma ORM with TypeScript for database operations, including setup, schema definition, queries, and advanced features.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Schema Definition](#schema-definition)
3. [Database Operations](#database-operations)
4. [Relationships](#relationships)
5. [Advanced Queries](#advanced-queries)
6. [Migrations](#migrations)
7. [Best Practices](#best-practices)

## Getting Started

### Installation

```bash
# Install Prisma CLI
npm install -D prisma

# Install Prisma Client
npm install @prisma/client

# Initialize Prisma
npx prisma init
```

### Basic Setup

```typescript
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Post {
  id        String   @id @default(cuid())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### Prisma Client Setup

```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma = globalForPrisma.prisma ?? new PrismaClient()

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

## Schema Definition

### Basic Models

```typescript
// prisma/schema.prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  age       Int?
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@map("users")
}

model Category {
  id          String   @id @default(cuid())
  name        String   @unique
  description String?
  posts       Post[]
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@map("categories")
}

model Post {
  id          String   @id @default(cuid())
  title       String
  content     String?
  published   Boolean  @default(false)
  authorId    String
  categoryId  String
  author      User     @relation(fields: [authorId], references: [id])
  category    Category @relation(fields: [categoryId], references: [id])
  tags        Tag[]
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@map("posts")
}

model Tag {
  id    String @id @default(cuid())
  name  String @unique
  posts Post[]

  @@map("tags")
}
```

### Advanced Schema Features

```typescript
// prisma/schema.prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  
  // Enums
  role      Role     @default(USER)
  status    UserStatus @default(ACTIVE)
  
  // JSON fields
  metadata  Json?
  
  // Optional fields
  phone     String?
  avatar    String?
  
  // Relations
  posts     Post[]
  comments  Comment[]
  profile   Profile?
  
  // Timestamps
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  // Indexes
  @@index([email])
  @@index([role, status])
  @@map("users")
}

model Profile {
  id       String  @id @default(cuid())
  bio      String?
  website  String?
  location String?
  userId   String  @unique
  user     User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@map("profiles")
}

// Enums
enum Role {
  USER
  ADMIN
  MODERATOR
}

enum UserStatus {
  ACTIVE
  INACTIVE
  SUSPENDED
}
```

## Database Operations

### Basic CRUD Operations

```typescript
// services/userService.ts
import { prisma } from '../lib/prisma'
import { User, Prisma } from '@prisma/client'

export class UserService {
  // Create user
  async createUser(data: Prisma.UserCreateInput): Promise<User> {
    return prisma.user.create({
      data
    })
  }

  // Get user by ID
  async getUserById(id: string): Promise<User | null> {
    return prisma.user.findUnique({
      where: { id }
    })
  }

  // Get user by email
  async getUserByEmail(email: string): Promise<User | null> {
    return prisma.user.findUnique({
      where: { email }
    })
  }

  // Get all users
  async getUsers(skip = 0, take = 10): Promise<User[]> {
    return prisma.user.findMany({
      skip,
      take,
      orderBy: { createdAt: 'desc' }
    })
  }

  // Update user
  async updateUser(id: string, data: Prisma.UserUpdateInput): Promise<User> {
    return prisma.user.update({
      where: { id },
      data
    })
  }

  // Delete user
  async deleteUser(id: string): Promise<User> {
    return prisma.user.delete({
      where: { id }
    })
  }

  // Search users
  async searchUsers(query: string): Promise<User[]> {
    return prisma.user.findMany({
      where: {
        OR: [
          { name: { contains: query, mode: 'insensitive' } },
          { email: { contains: query, mode: 'insensitive' } }
        ]
      }
    })
  }
}
```

### Advanced Queries

```typescript
// services/postService.ts
import { prisma } from '../lib/prisma'
import { Post, Prisma } from '@prisma/client'

export class PostService {
  // Get posts with author and category
  async getPostsWithRelations(): Promise<Post[]> {
    return prisma.post.findMany({
      include: {
        author: {
          select: {
            id: true,
            name: true,
            email: true
          }
        },
        category: true,
        tags: true
      }
    })
  }

  // Get published posts with pagination
  async getPublishedPosts(page = 1, limit = 10): Promise<{
    posts: Post[]
    total: number
    pages: number
  }> {
    const skip = (page - 1) * limit
    const [posts, total] = await Promise.all([
      prisma.post.findMany({
        where: { published: true },
        include: {
          author: {
            select: { name: true, email: true }
          },
          category: true,
          tags: true
        },
        skip,
        take: limit,
        orderBy: { createdAt: 'desc' }
      }),
      prisma.post.count({
        where: { published: true }
      })
    ])

    return {
      posts,
      total,
      pages: Math.ceil(total / limit)
    }
  }

  // Get posts by author
  async getPostsByAuthor(authorId: string): Promise<Post[]> {
    return prisma.post.findMany({
      where: { authorId },
      include: {
        category: true,
        tags: true
      },
      orderBy: { createdAt: 'desc' }
    })
  }

  // Get posts by category
  async getPostsByCategory(categoryId: string): Promise<Post[]> {
    return prisma.post.findMany({
      where: { categoryId },
      include: {
        author: {
          select: { name: true, email: true }
        },
        tags: true
      },
      orderBy: { createdAt: 'desc' }
    })
  }

  // Search posts
  async searchPosts(query: string): Promise<Post[]> {
    return prisma.post.findMany({
      where: {
        OR: [
          { title: { contains: query, mode: 'insensitive' } },
          { content: { contains: query, mode: 'insensitive' } }
        ],
        published: true
      },
      include: {
        author: {
          select: { name: true, email: true }
        },
        category: true,
        tags: true
      },
      orderBy: { createdAt: 'desc' }
    })
  }
}
```

## Relationships

### One-to-Many Relationships

```typescript
// prisma/schema.prisma
model User {
  id    String @id @default(cuid())
  name  String
  posts Post[]
}

model Post {
  id       String @id @default(cuid())
  title    String
  content  String
  authorId String
  author   User   @relation(fields: [authorId], references: [id])
}
```

### Many-to-Many Relationships

```typescript
// prisma/schema.prisma
model Post {
  id    String @id @default(cuid())
  title String
  tags  Tag[]
}

model Tag {
  id    String @id @default(cuid())
  name  String
  posts Post[]
}
```

### One-to-One Relationships

```typescript
// prisma/schema.prisma
model User {
  id      String   @id @default(cuid())
  name    String
  profile Profile?
}

model Profile {
  id     String @id @default(cuid())
  bio    String
  userId String @unique
  user   User   @relation(fields: [userId], references: [id])
}
```

### Working with Relationships

```typescript
// services/relationshipService.ts
import { prisma } from '../lib/prisma'

export class RelationshipService {
  // Create post with tags
  async createPostWithTags(data: {
    title: string
    content: string
    authorId: string
    categoryId: string
    tagNames: string[]
  }) {
    return prisma.post.create({
      data: {
        title: data.title,
        content: data.content,
        authorId: data.authorId,
        categoryId: data.categoryId,
        tags: {
          connectOrCreate: data.tagNames.map(name => ({
            where: { name },
            create: { name }
          }))
        }
      },
      include: {
        author: true,
        category: true,
        tags: true
      }
    })
  }

  // Get user with posts and profile
  async getUserWithRelations(userId: string) {
    return prisma.user.findUnique({
      where: { id: userId },
      include: {
        posts: {
          include: {
            category: true,
            tags: true
          }
        },
        profile: true
      }
    })
  }

  // Update post tags
  async updatePostTags(postId: string, tagNames: string[]) {
    return prisma.post.update({
      where: { id: postId },
      data: {
        tags: {
          set: [], // Remove all existing tags
          connectOrCreate: tagNames.map(name => ({
            where: { name },
            create: { name }
          }))
        }
      },
      include: {
        tags: true
      }
    })
  }
}
```

## Advanced Queries

### Aggregation Queries

```typescript
// services/analyticsService.ts
import { prisma } from '../lib/prisma'

export class AnalyticsService {
  // Get post statistics
  async getPostStats() {
    const [total, published, draft] = await Promise.all([
      prisma.post.count(),
      prisma.post.count({ where: { published: true } }),
      prisma.post.count({ where: { published: false } })
    ])

    return { total, published, draft }
  }

  // Get posts by month
  async getPostsByMonth() {
    return prisma.post.groupBy({
      by: ['createdAt'],
      _count: {
        id: true
      },
      where: {
        createdAt: {
          gte: new Date(new Date().getFullYear(), 0, 1)
        }
      }
    })
  }

  // Get most active authors
  async getMostActiveAuthors(limit = 10) {
    return prisma.user.findMany({
      select: {
        id: true,
        name: true,
        email: true,
        _count: {
          select: {
            posts: true
          }
        }
      },
      orderBy: {
        posts: {
          _count: 'desc'
        }
      },
      take: limit
    })
  }

  // Get category statistics
  async getCategoryStats() {
    return prisma.category.findMany({
      select: {
        id: true,
        name: true,
        _count: {
          select: {
            posts: true
          }
        }
      },
      orderBy: {
        posts: {
          _count: 'desc'
        }
      }
    })
  }
}
```

### Raw Queries

```typescript
// services/rawQueryService.ts
import { prisma } from '../lib/prisma'

export class RawQueryService {
  // Execute raw SQL
  async getUsersWithPostCount() {
    return prisma.$queryRaw`
      SELECT 
        u.id,
        u.name,
        u.email,
        COUNT(p.id) as post_count
      FROM users u
      LEFT JOIN posts p ON u.id = p.author_id
      GROUP BY u.id, u.name, u.email
      ORDER BY post_count DESC
    `
  }

  // Execute raw SQL with parameters
  async getPostsByDateRange(startDate: Date, endDate: Date) {
    return prisma.$queryRaw`
      SELECT 
        p.id,
        p.title,
        p.created_at,
        u.name as author_name
      FROM posts p
      JOIN users u ON p.author_id = u.id
      WHERE p.created_at BETWEEN ${startDate} AND ${endDate}
      ORDER BY p.created_at DESC
    `
  }

  // Execute raw SQL with Prisma types
  async getPostStats() {
    const result = await prisma.$queryRaw<{
      total_posts: number
      published_posts: number
      draft_posts: number
    }>`
      SELECT 
        COUNT(*) as total_posts,
        COUNT(CASE WHEN published = true THEN 1 END) as published_posts,
        COUNT(CASE WHEN published = false THEN 1 END) as draft_posts
      FROM posts
    `

    return result[0]
  }
}
```

### Transaction Operations

```typescript
// services/transactionService.ts
import { prisma } from '../lib/prisma'

export class TransactionService {
  // Create user with profile in transaction
  async createUserWithProfile(data: {
    name: string
    email: string
    bio?: string
  }) {
    return prisma.$transaction(async (tx) => {
      const user = await tx.user.create({
        data: {
          name: data.name,
          email: data.email
        }
      })

      const profile = await tx.profile.create({
        data: {
          bio: data.bio,
          userId: user.id
        }
      })

      return { user, profile }
    })
  }

  // Update post and create comment in transaction
  async updatePostWithComment(postId: string, commentData: {
    content: string
    authorId: string
  }) {
    return prisma.$transaction(async (tx) => {
      const post = await tx.post.update({
        where: { id: postId },
        data: { updatedAt: new Date() }
      })

      const comment = await tx.comment.create({
        data: {
          content: commentData.content,
          authorId: commentData.authorId,
          postId: postId
        }
      })

      return { post, comment }
    })
  }

  // Bulk operations in transaction
  async bulkCreatePosts(posts: Array<{
    title: string
    content: string
    authorId: string
    categoryId: string
  }>) {
    return prisma.$transaction(async (tx) => {
      const createdPosts = []
      
      for (const postData of posts) {
        const post = await tx.post.create({
          data: postData
        })
        createdPosts.push(post)
      }

      return createdPosts
    })
  }
}
```

## Migrations

### Creating Migrations

```bash
# Create migration
npx prisma migrate dev --name init

# Create migration without applying
npx prisma migrate dev --create-only --name add_user_profile

# Apply pending migrations
npx prisma migrate deploy

# Reset database
npx prisma migrate reset
```

### Migration Files

```sql
-- prisma/migrations/20230101000000_init/migration.sql
CREATE TABLE "User" (
    "id" TEXT NOT NULL,
    "email" TEXT NOT NULL,
    "name" TEXT,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt" TIMESTAMP(3) NOT NULL,
    CONSTRAINT "User_pkey" PRIMARY KEY ("id")
);

CREATE UNIQUE INDEX "User_email_key" ON "User"("email");
```

### Schema Changes

```typescript
// prisma/schema.prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  age       Int?     // Added field
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

## Best Practices

### Error Handling

```typescript
// services/errorHandlingService.ts
import { prisma } from '../lib/prisma'
import { Prisma } from '@prisma/client'

export class ErrorHandlingService {
  async createUserSafely(data: Prisma.UserCreateInput) {
    try {
      return await prisma.user.create({ data })
    } catch (error) {
      if (error instanceof Prisma.PrismaClientKnownRequestError) {
        if (error.code === 'P2002') {
          throw new Error('User with this email already exists')
        }
      }
      throw error
    }
  }

  async getUserSafely(id: string) {
    try {
      const user = await prisma.user.findUnique({
        where: { id }
      })
      
      if (!user) {
        throw new Error('User not found')
      }
      
      return user
    } catch (error) {
      if (error instanceof Prisma.PrismaClientKnownRequestError) {
        throw new Error('Database error occurred')
      }
      throw error
    }
  }
}
```

### Connection Management

```typescript
// lib/database.ts
import { PrismaClient } from '@prisma/client'

declare global {
  var __prisma: PrismaClient | undefined
}

export const prisma = globalThis.__prisma || new PrismaClient()

if (process.env.NODE_ENV !== 'production') {
  globalThis.__prisma = prisma
}

// Graceful shutdown
process.on('beforeExit', async () => {
  await prisma.$disconnect()
})
```

### Type Safety

```typescript
// types/prisma.ts
import { User, Post, Category } from '@prisma/client'

export type UserWithPosts = User & {
  posts: Post[]
}

export type PostWithAuthor = Post & {
  author: User
}

export type PostWithRelations = Post & {
  author: User
  category: Category
  tags: Tag[]
}

// Service with proper typing
export class TypedUserService {
  async getUserWithPosts(id: string): Promise<UserWithPosts | null> {
    return prisma.user.findUnique({
      where: { id },
      include: {
        posts: true
      }
    })
  }
}
```

## Exercises

1. **Create a Blog System**: Build a complete blog system with users, posts, categories, and tags.

2. **Implement User Authentication**: Create user authentication with Prisma and NextAuth.js.

3. **Build an E-commerce System**: Create an e-commerce system with products, orders, and customers.

4. **Create a Social Media App**: Build a social media app with posts, comments, likes, and follows.

5. **Implement Analytics Dashboard**: Create an analytics dashboard with Prisma aggregations.

## Resources

- [Prisma Documentation](https://www.prisma.io/docs/)
- [Prisma TypeScript Guide](https://www.prisma.io/docs/concepts/components/prisma-client/advanced-type-safety)
- [Prisma Best Practices](https://www.prisma.io/docs/guides/performance-and-optimization)
- [Prisma Examples](https://github.com/prisma/prisma-examples)


---

## 🎓 Lesson

For a detailed, graduate-level lesson on prisma and the Next-Generation ORM Paradigm, please see the [**Prisma and the Next-Generation ORM Paradigm Lesson**](./LESSON.md).
