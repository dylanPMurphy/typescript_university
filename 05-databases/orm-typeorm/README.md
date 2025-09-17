# TypeORM with TypeScript

This section covers using TypeORM with TypeScript for database operations, including entities, repositories, and advanced features.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Entities](#entities)
3. [Repositories](#repositories)
4. [Relationships](#relationships)
5. [Query Builder](#query-builder)
6. [Migrations](#migrations)
7. [Best Practices](#best-practices)

## Getting Started

### Installation

```bash
# Install TypeORM and database driver
npm install typeorm reflect-metadata

# Install database driver (choose one)
npm install pg                    # PostgreSQL
npm install mysql2               # MySQL
npm install sqlite3              # SQLite
npm install mssql                # SQL Server

# Install TypeORM CLI
npm install -D typeorm
```

### Basic Configuration

```typescript
// src/config/database.ts
import { DataSource } from 'typeorm'
import { User } from './entities/User'
import { Post } from './entities/Post'

export const AppDataSource = new DataSource({
  type: 'postgres',
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432'),
  username: process.env.DB_USERNAME || 'postgres',
  password: process.env.DB_PASSWORD || 'password',
  database: process.env.DB_NAME || 'myapp',
  entities: [User, Post],
  synchronize: process.env.NODE_ENV === 'development',
  logging: process.env.NODE_ENV === 'development',
  migrations: ['src/migrations/*.ts'],
  subscribers: ['src/subscribers/*.ts']
})

// Initialize database connection
export const initializeDatabase = async () => {
  try {
    await AppDataSource.initialize()
    console.log('Database connection established')
  } catch (error) {
    console.error('Error during database initialization:', error)
    process.exit(1)
  }
}
```

### Main Application Setup

```typescript
// src/index.ts
import 'reflect-metadata'
import { initializeDatabase } from './config/database'

async function main() {
  await initializeDatabase()
  
  // Your application logic here
  console.log('Application started')
}

main().catch(console.error)
```

## Entities

### Basic Entity

```typescript
// src/entities/User.ts
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn, UpdateDateColumn } from 'typeorm'

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column({ unique: true })
  email: string

  @Column()
  name: string

  @Column({ nullable: true })
  age: number

  @Column({ default: true })
  isActive: boolean

  @CreateDateColumn()
  createdAt: Date

  @UpdateDateColumn()
  updatedAt: Date
}
```

### Advanced Entity

```typescript
// src/entities/Post.ts
import { 
  Entity, 
  PrimaryGeneratedColumn, 
  Column, 
  CreateDateColumn, 
  UpdateDateColumn,
  ManyToOne,
  ManyToMany,
  JoinTable,
  Index
} from 'typeorm'
import { User } from './User'
import { Category } from './Category'
import { Tag } from './Tag'

@Entity('posts')
@Index(['title', 'published'])
export class Post {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  title: string

  @Column({ type: 'text', nullable: true })
  content: string

  @Column({ default: false })
  published: boolean

  @Column({ type: 'json', nullable: true })
  metadata: Record<string, any>

  @Column({ type: 'enum', enum: ['draft', 'published', 'archived'], default: 'draft' })
  status: 'draft' | 'published' | 'archived'

  @ManyToOne(() => User, user => user.posts, { onDelete: 'CASCADE' })
  author: User

  @Column()
  authorId: string

  @ManyToOne(() => Category, category => category.posts)
  category: Category

  @Column()
  categoryId: string

  @ManyToMany(() => Tag, tag => tag.posts)
  @JoinTable()
  tags: Tag[]

  @CreateDateColumn()
  createdAt: Date

  @UpdateDateColumn()
  updatedAt: Date
}
```

### Entity with Inheritance

```typescript
// src/entities/BaseEntity.ts
import { PrimaryGeneratedColumn, CreateDateColumn, UpdateDateColumn } from 'typeorm'

export abstract class BaseEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @CreateDateColumn()
  createdAt: Date

  @UpdateDateColumn()
  updatedAt: Date
}

// src/entities/Category.ts
import { Entity, Column, OneToMany } from 'typeorm'
import { BaseEntity } from './BaseEntity'
import { Post } from './Post'

@Entity('categories')
export class Category extends BaseEntity {
  @Column({ unique: true })
  name: string

  @Column({ nullable: true })
  description: string

  @OneToMany(() => Post, post => post.category)
  posts: Post[]
}
```

## Repositories

### Basic Repository

```typescript
// src/repositories/UserRepository.ts
import { Repository } from 'typeorm'
import { AppDataSource } from '../config/database'
import { User } from '../entities/User'

export class UserRepository {
  private repository: Repository<User>

  constructor() {
    this.repository = AppDataSource.getRepository(User)
  }

  async create(userData: Partial<User>): Promise<User> {
    const user = this.repository.create(userData)
    return this.repository.save(user)
  }

  async findById(id: string): Promise<User | null> {
    return this.repository.findOne({ where: { id } })
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.repository.findOne({ where: { email } })
  }

  async findAll(skip = 0, take = 10): Promise<User[]> {
    return this.repository.find({
      skip,
      take,
      order: { createdAt: 'DESC' }
    })
  }

  async update(id: string, userData: Partial<User>): Promise<User | null> {
    await this.repository.update(id, userData)
    return this.findById(id)
  }

  async delete(id: string): Promise<boolean> {
    const result = await this.repository.delete(id)
    return result.affected > 0
  }

  async search(query: string): Promise<User[]> {
    return this.repository
      .createQueryBuilder('user')
      .where('user.name ILIKE :query OR user.email ILIKE :query', { 
        query: `%${query}%` 
      })
      .getMany()
  }
}
```

### Advanced Repository

```typescript
// src/repositories/PostRepository.ts
import { Repository, SelectQueryBuilder } from 'typeorm'
import { AppDataSource } from '../config/database'
import { Post } from '../entities/Post'

export class PostRepository {
  private repository: Repository<Post>

  constructor() {
    this.repository = AppDataSource.getRepository(Post)
  }

  async create(postData: Partial<Post>): Promise<Post> {
    const post = this.repository.create(postData)
    return this.repository.save(post)
  }

  async findById(id: string): Promise<Post | null> {
    return this.repository.findOne({
      where: { id },
      relations: ['author', 'category', 'tags']
    })
  }

  async findPublished(skip = 0, take = 10): Promise<Post[]> {
    return this.repository.find({
      where: { published: true },
      relations: ['author', 'category', 'tags'],
      skip,
      take,
      order: { createdAt: 'DESC' }
    })
  }

  async findByAuthor(authorId: string): Promise<Post[]> {
    return this.repository.find({
      where: { authorId },
      relations: ['category', 'tags'],
      order: { createdAt: 'DESC' }
    })
  }

  async findByCategory(categoryId: string): Promise<Post[]> {
    return this.repository.find({
      where: { categoryId },
      relations: ['author', 'tags'],
      order: { createdAt: 'DESC' }
    })
  }

  async search(query: string): Promise<Post[]> {
    return this.repository
      .createQueryBuilder('post')
      .leftJoinAndSelect('post.author', 'author')
      .leftJoinAndSelect('post.category', 'category')
      .leftJoinAndSelect('post.tags', 'tags')
      .where('post.title ILIKE :query OR post.content ILIKE :query', { 
        query: `%${query}%` 
      })
      .andWhere('post.published = :published', { published: true })
      .orderBy('post.createdAt', 'DESC')
      .getMany()
  }

  async getStats(): Promise<{
    total: number
    published: number
    draft: number
  }> {
    const [total, published, draft] = await Promise.all([
      this.repository.count(),
      this.repository.count({ where: { published: true } }),
      this.repository.count({ where: { published: false } })
    ])

    return { total, published, draft }
  }

  async getPostsByMonth(): Promise<Array<{ month: string; count: number }>> {
    return this.repository
      .createQueryBuilder('post')
      .select('DATE_TRUNC(\'month\', post.createdAt)', 'month')
      .addSelect('COUNT(*)', 'count')
      .where('post.createdAt >= :startDate', { 
        startDate: new Date(new Date().getFullYear(), 0, 1) 
      })
      .groupBy('DATE_TRUNC(\'month\', post.createdAt)')
      .orderBy('month', 'ASC')
      .getRawMany()
  }
}
```

## Relationships

### One-to-Many Relationship

```typescript
// src/entities/User.ts
import { Entity, PrimaryGeneratedColumn, Column, OneToMany } from 'typeorm'
import { Post } from './Post'

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @Column({ unique: true })
  email: string

  @OneToMany(() => Post, post => post.author)
  posts: Post[]
}

// src/entities/Post.ts
import { Entity, PrimaryGeneratedColumn, Column, ManyToOne, JoinColumn } from 'typeorm'
import { User } from './User'

@Entity('posts')
export class Post {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  title: string

  @Column({ type: 'text' })
  content: string

  @ManyToOne(() => User, user => user.posts)
  @JoinColumn({ name: 'authorId' })
  author: User

  @Column()
  authorId: string
}
```

### Many-to-Many Relationship

```typescript
// src/entities/Post.ts
import { Entity, PrimaryGeneratedColumn, Column, ManyToMany, JoinTable } from 'typeorm'
import { Tag } from './Tag'

@Entity('posts')
export class Post {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  title: string

  @ManyToMany(() => Tag, tag => tag.posts)
  @JoinTable({
    name: 'post_tags',
    joinColumn: { name: 'postId', referencedColumnName: 'id' },
    inverseJoinColumn: { name: 'tagId', referencedColumnName: 'id' }
  })
  tags: Tag[]
}

// src/entities/Tag.ts
import { Entity, PrimaryGeneratedColumn, Column, ManyToMany } from 'typeorm'
import { Post } from './Post'

@Entity('tags')
export class Tag {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column({ unique: true })
  name: string

  @ManyToMany(() => Post, post => post.tags)
  posts: Post[]
}
```

### One-to-One Relationship

```typescript
// src/entities/User.ts
import { Entity, PrimaryGeneratedColumn, Column, OneToOne } from 'typeorm'
import { Profile } from './Profile'

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @OneToOne(() => Profile, profile => profile.user)
  profile: Profile
}

// src/entities/Profile.ts
import { Entity, PrimaryGeneratedColumn, Column, OneToOne, JoinColumn } from 'typeorm'
import { User } from './User'

@Entity('profiles')
export class Profile {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column({ nullable: true })
  bio: string

  @Column({ nullable: true })
  website: string

  @OneToOne(() => User, user => user.profile)
  @JoinColumn()
  user: User

  @Column()
  userId: string
}
```

## Query Builder

### Basic Query Builder

```typescript
// src/services/QueryService.ts
import { AppDataSource } from '../config/database'
import { Post } from '../entities/Post'

export class QueryService {
  async getPostsWithFilters(filters: {
    authorId?: string
    categoryId?: string
    published?: boolean
    search?: string
    skip?: number
    take?: number
  }) {
    const queryBuilder = AppDataSource
      .getRepository(Post)
      .createQueryBuilder('post')
      .leftJoinAndSelect('post.author', 'author')
      .leftJoinAndSelect('post.category', 'category')
      .leftJoinAndSelect('post.tags', 'tags')

    if (filters.authorId) {
      queryBuilder.andWhere('post.authorId = :authorId', { authorId: filters.authorId })
    }

    if (filters.categoryId) {
      queryBuilder.andWhere('post.categoryId = :categoryId', { categoryId: filters.categoryId })
    }

    if (filters.published !== undefined) {
      queryBuilder.andWhere('post.published = :published', { published: filters.published })
    }

    if (filters.search) {
      queryBuilder.andWhere(
        '(post.title ILIKE :search OR post.content ILIKE :search)',
        { search: `%${filters.search}%` }
      )
    }

    queryBuilder
      .orderBy('post.createdAt', 'DESC')
      .skip(filters.skip || 0)
      .take(filters.take || 10)

    return queryBuilder.getManyAndCount()
  }

  async getPostsByTag(tagName: string) {
    return AppDataSource
      .getRepository(Post)
      .createQueryBuilder('post')
      .leftJoinAndSelect('post.author', 'author')
      .leftJoinAndSelect('post.category', 'category')
      .leftJoinAndSelect('post.tags', 'tags')
      .where('tags.name = :tagName', { tagName })
      .orderBy('post.createdAt', 'DESC')
      .getMany()
  }

  async getAuthorStats() {
    return AppDataSource
      .getRepository(Post)
      .createQueryBuilder('post')
      .leftJoin('post.author', 'author')
      .select('author.id', 'authorId')
      .addSelect('author.name', 'authorName')
      .addSelect('COUNT(post.id)', 'postCount')
      .groupBy('author.id, author.name')
      .orderBy('postCount', 'DESC')
      .getRawMany()
  }
}
```

### Advanced Query Builder

```typescript
// src/services/AdvancedQueryService.ts
import { AppDataSource } from '../config/database'
import { Post } from '../entities/Post'
import { User } from '../entities/User'

export class AdvancedQueryService {
  async getPostsWithComplexFilters(filters: {
    dateRange?: { start: Date; end: Date }
    authorIds?: string[]
    categoryIds?: string[]
    tagNames?: string[]
    minWordCount?: number
    maxWordCount?: number
  }) {
    const queryBuilder = AppDataSource
      .getRepository(Post)
      .createQueryBuilder('post')
      .leftJoinAndSelect('post.author', 'author')
      .leftJoinAndSelect('post.category', 'category')
      .leftJoinAndSelect('post.tags', 'tags')

    if (filters.dateRange) {
      queryBuilder.andWhere('post.createdAt BETWEEN :startDate AND :endDate', {
        startDate: filters.dateRange.start,
        endDate: filters.dateRange.end
      })
    }

    if (filters.authorIds && filters.authorIds.length > 0) {
      queryBuilder.andWhere('post.authorId IN (:...authorIds)', {
        authorIds: filters.authorIds
      })
    }

    if (filters.categoryIds && filters.categoryIds.length > 0) {
      queryBuilder.andWhere('post.categoryId IN (:...categoryIds)', {
        categoryIds: filters.categoryIds
      })
    }

    if (filters.tagNames && filters.tagNames.length > 0) {
      queryBuilder.andWhere('tags.name IN (:...tagNames)', {
        tagNames: filters.tagNames
      })
    }

    if (filters.minWordCount) {
      queryBuilder.andWhere('LENGTH(post.content) - LENGTH(REPLACE(post.content, \' \', \'\')) + 1 >= :minWordCount', {
        minWordCount: filters.minWordCount
      })
    }

    if (filters.maxWordCount) {
      queryBuilder.andWhere('LENGTH(post.content) - LENGTH(REPLACE(post.content, \' \', \'\')) + 1 <= :maxWordCount', {
        maxWordCount: filters.maxWordCount
      })
    }

    return queryBuilder
      .orderBy('post.createdAt', 'DESC')
      .getMany()
  }

  async getPostsWithSubquery() {
    return AppDataSource
      .getRepository(Post)
      .createQueryBuilder('post')
      .leftJoinAndSelect('post.author', 'author')
      .where('post.authorId IN (SELECT id FROM users WHERE isActive = true)')
      .andWhere('post.published = true')
      .orderBy('post.createdAt', 'DESC')
      .getMany()
  }

  async getPostsWithRawSQL() {
    return AppDataSource
      .getRepository(Post)
      .createQueryBuilder('post')
      .leftJoinAndSelect('post.author', 'author')
      .leftJoinAndSelect('post.category', 'category')
      .where('post.createdAt >= :date', { date: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) })
      .andWhere('EXISTS (SELECT 1 FROM post_tags pt JOIN tags t ON pt.tagId = t.id WHERE pt.postId = post.id AND t.name = :tagName)', {
        tagName: 'typescript'
      })
      .getMany()
  }
}
```

## Migrations

### Creating Migrations

```bash
# Generate migration
npx typeorm migration:generate -d src/config/database.ts src/migrations/InitialMigration

# Create empty migration
npx typeorm migration:create -d src/config/database.ts src/migrations/AddUserProfile

# Run migrations
npx typeorm migration:run -d src/config/database.ts

# Revert migration
npx typeorm migration:revert -d src/config/database.ts
```

### Migration Files

```typescript
// src/migrations/1700000000000-InitialMigration.ts
import { MigrationInterface, QueryRunner } from 'typeorm'

export class InitialMigration1700000000000 implements MigrationInterface {
  name = 'InitialMigration1700000000000'

  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      CREATE TABLE "users" (
        "id" uuid NOT NULL DEFAULT uuid_generate_v4(),
        "email" character varying NOT NULL,
        "name" character varying NOT NULL,
        "age" integer,
        "isActive" boolean NOT NULL DEFAULT true,
        "createdAt" TIMESTAMP NOT NULL DEFAULT now(),
        "updatedAt" TIMESTAMP NOT NULL DEFAULT now(),
        CONSTRAINT "UQ_users_email" UNIQUE ("email"),
        CONSTRAINT "PK_users_id" PRIMARY KEY ("id")
      )
    `)

    await queryRunner.query(`
      CREATE TABLE "posts" (
        "id" uuid NOT NULL DEFAULT uuid_generate_v4(),
        "title" character varying NOT NULL,
        "content" text,
        "published" boolean NOT NULL DEFAULT false,
        "authorId" uuid NOT NULL,
        "createdAt" TIMESTAMP NOT NULL DEFAULT now(),
        "updatedAt" TIMESTAMP NOT NULL DEFAULT now(),
        CONSTRAINT "PK_posts_id" PRIMARY KEY ("id")
      )
    `)

    await queryRunner.query(`
      ALTER TABLE "posts" 
      ADD CONSTRAINT "FK_posts_authorId" 
      FOREIGN KEY ("authorId") REFERENCES "users"("id") ON DELETE CASCADE
    `)
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`ALTER TABLE "posts" DROP CONSTRAINT "FK_posts_authorId"`)
    await queryRunner.query(`DROP TABLE "posts"`)
    await queryRunner.query(`DROP TABLE "users"`)
  }
}
```

### Custom Migration

```typescript
// src/migrations/1700000000001-AddUserProfile.ts
import { MigrationInterface, QueryRunner, Table, ForeignKey } from 'typeorm'

export class AddUserProfile1700000000001 implements MigrationInterface {
  name = 'AddUserProfile1700000000001'

  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.createTable(
      new Table({
        name: 'profiles',
        columns: [
          {
            name: 'id',
            type: 'uuid',
            isPrimary: true,
            generationStrategy: 'uuid',
            default: 'uuid_generate_v4()'
          },
          {
            name: 'bio',
            type: 'text',
            isNullable: true
          },
          {
            name: 'website',
            type: 'varchar',
            isNullable: true
          },
          {
            name: 'userId',
            type: 'uuid',
            isUnique: true
          },
          {
            name: 'createdAt',
            type: 'timestamp',
            default: 'now()'
          },
          {
            name: 'updatedAt',
            type: 'timestamp',
            default: 'now()'
          }
        ]
      }),
      true
    )

    await queryRunner.createForeignKey(
      'profiles',
      new ForeignKey({
        columnNames: ['userId'],
        referencedColumnNames: ['id'],
        referencedTableName: 'users',
        onDelete: 'CASCADE'
      })
    )
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.dropTable('profiles')
  }
}
```

## Best Practices

### Error Handling

```typescript
// src/services/ErrorHandlingService.ts
import { AppDataSource } from '../config/database'
import { User } from '../entities/User'
import { QueryFailedError, EntityNotFoundError } from 'typeorm'

export class ErrorHandlingService {
  private userRepository = AppDataSource.getRepository(User)

  async createUserSafely(userData: Partial<User>): Promise<User> {
    try {
      const user = this.userRepository.create(userData)
      return await this.userRepository.save(user)
    } catch (error) {
      if (error instanceof QueryFailedError) {
        if (error.message.includes('duplicate key value')) {
          throw new Error('User with this email already exists')
        }
      }
      throw error
    }
  }

  async getUserSafely(id: string): Promise<User> {
    try {
      const user = await this.userRepository.findOne({ where: { id } })
      if (!user) {
        throw new EntityNotFoundError(User, id)
      }
      return user
    } catch (error) {
      if (error instanceof EntityNotFoundError) {
        throw new Error('User not found')
      }
      throw error
    }
  }
}
```

### Connection Management

```typescript
// src/config/database.ts
import { DataSource } from 'typeorm'
import { User } from './entities/User'
import { Post } from './entities/Post'

export const AppDataSource = new DataSource({
  type: 'postgres',
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432'),
  username: process.env.DB_USERNAME || 'postgres',
  password: process.env.DB_PASSWORD || 'password',
  database: process.env.DB_NAME || 'myapp',
  entities: [User, Post],
  synchronize: process.env.NODE_ENV === 'development',
  logging: process.env.NODE_ENV === 'development',
  migrations: ['src/migrations/*.ts'],
  subscribers: ['src/subscribers/*.ts'],
  poolSize: 10,
  acquireTimeout: 60000,
  timeout: 60000
})

// Graceful shutdown
process.on('SIGINT', async () => {
  if (AppDataSource.isInitialized) {
    await AppDataSource.destroy()
    console.log('Database connection closed')
    process.exit(0)
  }
})
```

### Type Safety

```typescript
// src/types/Repository.ts
import { Repository, EntityTarget } from 'typeorm'
import { AppDataSource } from '../config/database'

export class BaseRepository<T> {
  protected repository: Repository<T>

  constructor(entity: EntityTarget<T>) {
    this.repository = AppDataSource.getRepository(entity)
  }

  async create(data: Partial<T>): Promise<T> {
    const entity = this.repository.create(data)
    return this.repository.save(entity)
  }

  async findById(id: string): Promise<T | null> {
    return this.repository.findOne({ where: { id } as any })
  }

  async findAll(): Promise<T[]> {
    return this.repository.find()
  }

  async update(id: string, data: Partial<T>): Promise<T | null> {
    await this.repository.update(id, data)
    return this.findById(id)
  }

  async delete(id: string): Promise<boolean> {
    const result = await this.repository.delete(id)
    return result.affected > 0
  }
}

// Usage
export class UserRepository extends BaseRepository<User> {
  constructor() {
    super(User)
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.repository.findOne({ where: { email } })
  }
}
```

## Exercises

1. **Create a Blog System**: Build a complete blog system with users, posts, categories, and tags using TypeORM.

2. **Implement User Authentication**: Create user authentication with TypeORM and JWT.

3. **Build an E-commerce System**: Create an e-commerce system with products, orders, and customers.

4. **Create a Social Media App**: Build a social media app with posts, comments, likes, and follows.

5. **Implement Analytics Dashboard**: Create an analytics dashboard with TypeORM aggregations.

## Resources

- [TypeORM Documentation](https://typeorm.io/)
- [TypeORM TypeScript Guide](https://typeorm.io/active-record-data-mapper)
- [TypeORM Best Practices](https://typeorm.io/relations)
- [TypeORM Examples](https://github.com/typeorm/typeorm/tree/master/sample)


---

## 🎓 Lesson

For a detailed, graduate-level lesson on typeORM and the Data Mapper/Active Record Patterns, please see the [**TypeORM and the Data Mapper/Active Record Patterns Lesson**](./LESSON.md).
