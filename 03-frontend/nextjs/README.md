# Next.js with TypeScript

This section covers building full-stack applications with Next.js and TypeScript, including the App Router, API routes, and modern features.

## Table of Contents

1. [Getting Started](#getting-started)
2. [App Router](#app-router)
3. [Pages and Layouts](#pages-and-layouts)
4. [API Routes](#api-routes)
5. [Data Fetching](#data-fetching)
6. [Middleware](#middleware)
7. [Authentication](#authentication)
8. [Deployment](#deployment)
9. [Best Practices](#best-practices)

## Getting Started

### Project Setup

```bash
# Create Next.js app with TypeScript
npx create-next-app@latest my-app --typescript

# Or with specific options
npx create-next-app@latest my-app --typescript --tailwind --eslint --app

# Install additional dependencies
npm install @types/node @types/react @types/react-dom
```

### Basic Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["dom", "dom.iterable", "es6"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    appDir: true,
  },
  typescript: {
    ignoreBuildErrors: false,
  },
  eslint: {
    ignoreDuringBuilds: false,
  },
}

module.exports = nextConfig
```

## App Router

### File Structure

```
app/
├── layout.tsx          # Root layout
├── page.tsx           # Home page
├── loading.tsx        # Loading UI
├── error.tsx          # Error UI
├── not-found.tsx      # 404 page
├── globals.css        # Global styles
├── api/               # API routes
│   └── users/
│       └── route.ts
├── dashboard/         # Dashboard pages
│   ├── layout.tsx
│   ├── page.tsx
│   └── settings/
│       └── page.tsx
└── blog/
    ├── page.tsx
    └── [slug]/
        └── page.tsx
```

### Root Layout

```typescript
// app/layout.tsx
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import './globals.css'

const inter = Inter({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: 'My Next.js App',
  description: 'A Next.js app with TypeScript',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <nav>
          <a href="/">Home</a>
          <a href="/dashboard">Dashboard</a>
          <a href="/blog">Blog</a>
        </nav>
        <main>{children}</main>
      </body>
    </html>
  )
}
```

### Pages

```typescript
// app/page.tsx
import Link from 'next/link'

export default function HomePage() {
  return (
    <div>
      <h1>Welcome to Next.js with TypeScript</h1>
      <p>This is the home page</p>
      <Link href="/dashboard">Go to Dashboard</Link>
    </div>
  )
}
```

### Dynamic Routes

```typescript
// app/blog/[slug]/page.tsx
import { notFound } from 'next/navigation'

interface BlogPost {
  id: string
  title: string
  content: string
  publishedAt: string
}

interface PageProps {
  params: Promise<{ slug: string }>
}

async function getBlogPost(slug: string): Promise<BlogPost | null> {
  // Fetch blog post from API or database
  const response = await fetch(`https://api.example.com/blog/${slug}`)
  if (!response.ok) return null
  return response.json()
}

export default async function BlogPostPage({ params }: PageProps) {
  const { slug } = await params
  const post = await getBlogPost(slug)

  if (!post) {
    notFound()
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <time>{post.publishedAt}</time>
      <div>{post.content}</div>
    </article>
  )
}

// Generate static params for static generation
export async function generateStaticParams() {
  const posts = await fetch('https://api.example.com/blog').then(res => res.json())
  
  return posts.map((post: BlogPost) => ({
    slug: post.id,
  }))
}
```

## Pages and Layouts

### Nested Layouts

```typescript
// app/dashboard/layout.tsx
import { ReactNode } from 'react'

interface DashboardLayoutProps {
  children: ReactNode
}

export default function DashboardLayout({ children }: DashboardLayoutProps) {
  return (
    <div className="dashboard-layout">
      <aside className="sidebar">
        <nav>
          <a href="/dashboard">Overview</a>
          <a href="/dashboard/settings">Settings</a>
          <a href="/dashboard/profile">Profile</a>
        </nav>
      </aside>
      <main className="content">
        {children}
      </main>
    </div>
  )
}
```

### Loading and Error UI

```typescript
// app/loading.tsx
export default function Loading() {
  return (
    <div className="loading">
      <div className="spinner" />
      <p>Loading...</p>
    </div>
  )
}

// app/error.tsx
'use client'

import { useEffect } from 'react'

interface ErrorProps {
  error: Error & { digest?: string }
  reset: () => void
}

export default function Error({ error, reset }: ErrorProps) {
  useEffect(() => {
    console.error(error)
  }, [error])

  return (
    <div className="error">
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  )
}

// app/not-found.tsx
export default function NotFound() {
  return (
    <div className="not-found">
      <h2>Not Found</h2>
      <p>Could not find the requested resource</p>
    </div>
  )
}
```

### Metadata

```typescript
// app/blog/[slug]/page.tsx
import type { Metadata } from 'next'

interface PageProps {
  params: Promise<{ slug: string }>
}

export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
  const { slug } = await params
  const post = await getBlogPost(slug)

  return {
    title: post?.title || 'Blog Post',
    description: post?.excerpt || 'A blog post',
    openGraph: {
      title: post?.title,
      description: post?.excerpt,
      images: [post?.image || '/default-image.jpg'],
    },
  }
}
```

## API Routes

### Basic API Route

```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server'

interface User {
  id: string
  name: string
  email: string
}

// GET /api/users
export async function GET(request: NextRequest) {
  try {
    const users: User[] = await fetchUsers()
    return NextResponse.json(users)
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to fetch users' },
      { status: 500 }
    )
  }
}

// POST /api/users
export async function POST(request: NextRequest) {
  try {
    const body = await request.json()
    const { name, email } = body

    if (!name || !email) {
      return NextResponse.json(
        { error: 'Name and email are required' },
        { status: 400 }
      )
    }

    const user = await createUser({ name, email })
    return NextResponse.json(user, { status: 201 })
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to create user' },
      { status: 500 }
    )
  }
}

async function fetchUsers(): Promise<User[]> {
  // Fetch users from database
  return []
}

async function createUser(userData: Omit<User, 'id'>): Promise<User> {
  // Create user in database
  return {
    id: Math.random().toString(36).substr(2, 9),
    ...userData
  }
}
```

### Dynamic API Routes

```typescript
// app/api/users/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server'

interface RouteParams {
  params: Promise<{ id: string }>
}

// GET /api/users/[id]
export async function GET(request: NextRequest, { params }: RouteParams) {
  const { id } = await params
  
  try {
    const user = await fetchUser(id)
    if (!user) {
      return NextResponse.json(
        { error: 'User not found' },
        { status: 404 }
      )
    }
    return NextResponse.json(user)
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to fetch user' },
      { status: 500 }
    )
  }
}

// PUT /api/users/[id]
export async function PUT(request: NextRequest, { params }: RouteParams) {
  const { id } = await params
  
  try {
    const body = await request.json()
    const user = await updateUser(id, body)
    return NextResponse.json(user)
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to update user' },
      { status: 500 }
    )
  }
}

// DELETE /api/users/[id]
export async function DELETE(request: NextRequest, { params }: RouteParams) {
  const { id } = await params
  
  try {
    await deleteUser(id)
    return NextResponse.json({ success: true })
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to delete user' },
      { status: 500 }
    )
  }
}
```

### API Route with Middleware

```typescript
// app/api/protected/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { verifyToken } from '@/lib/auth'

export async function GET(request: NextRequest) {
  try {
    const token = request.headers.get('authorization')?.replace('Bearer ', '')
    
    if (!token) {
      return NextResponse.json(
        { error: 'No token provided' },
        { status: 401 }
      )
    }

    const user = await verifyToken(token)
    if (!user) {
      return NextResponse.json(
        { error: 'Invalid token' },
        { status: 401 }
      )
    }

    return NextResponse.json({ user })
  } catch (error) {
    return NextResponse.json(
      { error: 'Authentication failed' },
      { status: 401 }
    )
  }
}
```

## Data Fetching

### Server Components

```typescript
// app/blog/page.tsx
import Link from 'next/link'

interface BlogPost {
  id: string
  title: string
  excerpt: string
  publishedAt: string
}

async function getBlogPosts(): Promise<BlogPost[]> {
  const response = await fetch('https://api.example.com/blog', {
    next: { revalidate: 3600 } // Revalidate every hour
  })
  
  if (!response.ok) {
    throw new Error('Failed to fetch blog posts')
  }
  
  return response.json()
}

export default async function BlogPage() {
  const posts = await getBlogPosts()

  return (
    <div>
      <h1>Blog Posts</h1>
      <ul>
        {posts.map(post => (
          <li key={post.id}>
            <Link href={`/blog/${post.id}`}>
              <h2>{post.title}</h2>
              <p>{post.excerpt}</p>
              <time>{post.publishedAt}</time>
            </Link>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### Client Components

```typescript
// app/dashboard/users/page.tsx
'use client'

import { useState, useEffect } from 'react'

interface User {
  id: string
  name: string
  email: string
}

export default function UsersPage() {
  const [users, setUsers] = useState<User[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch('/api/users')
        if (!response.ok) {
          throw new Error('Failed to fetch users')
        }
        const data = await response.json()
        setUsers(data)
      } catch (err) {
        setError(err instanceof Error ? err.message : 'An error occurred')
      } finally {
        setLoading(false)
      }
    }

    fetchUsers()
  }, [])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>

  return (
    <div>
      <h1>Users</h1>
      <ul>
        {users.map(user => (
          <li key={user.id}>
            <strong>{user.name}</strong> - {user.email}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### SWR for Data Fetching

```typescript
// app/dashboard/posts/page.tsx
'use client'

import useSWR from 'swr'

interface Post {
  id: string
  title: string
  content: string
  publishedAt: string
}

const fetcher = (url: string) => fetch(url).then(res => res.json())

export default function PostsPage() {
  const { data, error, isLoading } = useSWR<Post[]>('/api/posts', fetcher)

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return (
    <div>
      <h1>Posts</h1>
      <ul>
        {data?.map(post => (
          <li key={post.id}>
            <h2>{post.title}</h2>
            <p>{post.content}</p>
            <time>{post.publishedAt}</time>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## Middleware

### Basic Middleware

```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // Add custom header
  const response = NextResponse.next()
  response.headers.set('x-custom-header', 'my-value')
  
  return response
}

export const config = {
  matcher: '/api/:path*'
}
```

### Authentication Middleware

```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'
import { verifyToken } from '@/lib/auth'

export async function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token')?.value
  
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  try {
    const user = await verifyToken(token)
    if (!user) {
      return NextResponse.redirect(new URL('/login', request.url))
    }

    // Add user to headers
    const response = NextResponse.next()
    response.headers.set('x-user-id', user.id)
    response.headers.set('x-user-email', user.email)
    
    return response
  } catch (error) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
}

export const config = {
  matcher: [
    '/dashboard/:path*',
    '/api/protected/:path*'
  ]
}
```

## Authentication

### NextAuth.js Setup

```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth'
import CredentialsProvider from 'next-auth/providers/credentials'
import { NextAuthOptions } from 'next-auth'

const authOptions: NextAuthOptions = {
  providers: [
    CredentialsProvider({
      name: 'credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' }
      },
      async authorize(credentials) {
        if (!credentials?.email || !credentials?.password) {
          return null
        }

        // Verify credentials
        const user = await verifyUser(credentials.email, credentials.password)
        if (!user) return null

        return {
          id: user.id,
          email: user.email,
          name: user.name
        }
      }
    })
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.id = user.id
      }
      return token
    },
    async session({ session, token }) {
      if (token) {
        session.user.id = token.id as string
      }
      return session
    }
  },
  pages: {
    signIn: '/login',
    error: '/auth/error'
  }
}

const handler = NextAuth(authOptions)
export { handler as GET, handler as POST }
```

### Protected Route Component

```typescript
// components/ProtectedRoute.tsx
'use client'

import { useSession } from 'next-auth/react'
import { useRouter } from 'next/navigation'
import { useEffect } from 'react'

interface ProtectedRouteProps {
  children: React.ReactNode
}

export default function ProtectedRoute({ children }: ProtectedRouteProps) {
  const { data: session, status } = useSession()
  const router = useRouter()

  useEffect(() => {
    if (status === 'loading') return
    if (!session) router.push('/login')
  }, [session, status, router])

  if (status === 'loading') {
    return <div>Loading...</div>
  }

  if (!session) {
    return null
  }

  return <>{children}</>
}
```

## Deployment

### Vercel Deployment

```json
// vercel.json
{
  "functions": {
    "app/api/**/*.ts": {
      "maxDuration": 30
    }
  },
  "env": {
    "DATABASE_URL": "@database_url",
    "NEXTAUTH_SECRET": "@nextauth_secret",
    "NEXTAUTH_URL": "@nextauth_url"
  }
}
```

### Environment Variables

```bash
# .env.local
DATABASE_URL="postgresql://user:password@localhost:5432/mydb"
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"
NEXT_PUBLIC_API_URL="https://api.example.com"
```

### Docker Configuration

```dockerfile
# Dockerfile
FROM node:18-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

RUN npm run build

# Production image, copy all the files and run next
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

## Best Practices

1. **Use App Router** for new projects
2. **Implement proper error boundaries** and loading states
3. **Use Server Components** when possible for better performance
4. **Implement proper TypeScript types** for all data
5. **Use middleware** for authentication and authorization
6. **Implement proper SEO** with metadata
7. **Use environment variables** for configuration
8. **Implement proper error handling** in API routes
9. **Use proper caching strategies** for data fetching
10. **Implement proper security measures** for authentication

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js TypeScript Documentation](https://nextjs.org/docs/basic-features/typescript)
- [NextAuth.js Documentation](https://next-auth.js.org/)
- [Vercel Deployment Guide](https://vercel.com/docs/deployments/overview)


---

## 🎓 Lesson

For a detailed, graduate-level lesson on full-Stack TypeScript with the Next.js App Router, please see the [**Full-Stack TypeScript with the Next.js App Router Lesson**](./LESSON.md).
