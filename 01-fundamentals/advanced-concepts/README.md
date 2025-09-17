# Advanced TypeScript Concepts

This section covers advanced TypeScript concepts including generics, utility types, conditional types, and advanced patterns.

## Table of Contents

1. [Advanced Generics](#advanced-generics)
2. [Utility Types](#utility-types)
3. [Conditional Types](#conditional-types)
4. [Template Literal Types](#template-literal-types)
5. [Recursive Types](#recursive-types)
6. [Branded Types](#branded-types)
7. [Advanced Patterns](#advanced-patterns)

## Advanced Generics

### Generic Constraints

```typescript
// Basic constraint
interface Lengthwise {
  length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
  console.log(arg.length);
  return arg;
}

// Multiple constraints
interface Serializable {
  serialize(): string;
}

interface Identifiable {
  id: string;
}

function processItem<T extends Serializable & Identifiable>(item: T): string {
  return `${item.id}: ${item.serialize()}`;
}

// Constraint with keyof
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Constraint with function types
function callWithCallback<T extends (...args: any[]) => any>(
  fn: T,
  ...args: Parameters<T>
): ReturnType<T> {
  return fn(...args);
}
```

### Generic Classes with Constraints

```typescript
// Generic class with constraints
class Repository<T extends { id: string }> {
  private items: Map<string, T> = new Map();
  
  add(item: T): void {
    this.items.set(item.id, item);
  }
  
  get(id: string): T | undefined {
    return this.items.get(id);
  }
  
  getAll(): T[] {
    return Array.from(this.items.values());
  }
  
  update(id: string, updates: Partial<Omit<T, 'id'>>): boolean {
    const item = this.items.get(id);
    if (item) {
      this.items.set(id, { ...item, ...updates });
      return true;
    }
    return false;
  }
}

// Usage
interface User {
  id: string;
  name: string;
  email: string;
}

const userRepo = new Repository<User>();
userRepo.add({ id: '1', name: 'Alice', email: 'alice@example.com' });
```

### Mapped Types with Generics

```typescript
// Make all properties optional
type Partial<T> = {
  [P in keyof T]?: T[P];
};

// Make all properties required
type Required<T> = {
  [P in keyof T]-?: T[P];
};

// Make all properties readonly
type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

// Pick specific properties
type Pick<T, K extends keyof T> = {
  [P in K]: T[P];
};

// Omit specific properties
type Omit<T, K extends keyof T> = Pick<T, Exclude<keyof T, K>>;

// Record type
type Record<K extends keyof any, T> = {
  [P in K]: T;
};

// Custom mapped type
type Stringify<T> = {
  [K in keyof T]: string;
};

interface Config {
  apiUrl: string;
  timeout: number;
  retries: number;
}

type StringConfig = Stringify<Config>;
// { apiUrl: string; timeout: string; retries: string; }
```

## Utility Types

### Built-in Utility Types

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age: number;
  isActive: boolean;
}

// Partial - makes all properties optional
type PartialUser = Partial<User>;
// { id?: number; name?: string; email?: string; age?: number; isActive?: boolean; }

// Required - makes all properties required
type RequiredUser = Required<PartialUser>;
// { id: number; name: string; email: string; age: number; isActive: boolean; }

// Readonly - makes all properties readonly
type ReadonlyUser = Readonly<User>;
// { readonly id: number; readonly name: string; ... }

// Pick - select specific properties
type UserProfile = Pick<User, 'id' | 'name' | 'email'>;
// { id: number; name: string; email: string; }

// Omit - exclude specific properties
type CreateUser = Omit<User, 'id'>;
// { name: string; email: string; age: number; isActive: boolean; }

// Record - create object type with specific keys and values
type UserRoles = Record<string, string[]>;
// { [key: string]: string[]; }

// Exclude - exclude types from union
type NonString = Exclude<string | number | boolean, string>;
// number | boolean

// Extract - extract types from union
type StringOrNumber = Extract<string | number | boolean, string | number>;
// string | number

// NonNullable - exclude null and undefined
type NonNullString = NonNullable<string | null | undefined>;
// string

// Parameters - extract parameter types from function
type AddParams = Parameters<(a: number, b: number) => number>;
// [a: number, b: number]

// ReturnType - extract return type from function
type AddReturn = ReturnType<(a: number, b: number) => number>;
// number

// ConstructorParameters - extract constructor parameter types
type DateConstructorParams = ConstructorParameters<typeof Date>;
// [value?: string | number | Date | undefined]

// InstanceType - extract instance type from constructor
type DateInstance = InstanceType<typeof Date>;
// Date
```

### Custom Utility Types

```typescript
// Deep partial - makes all properties optional recursively
type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

// Deep readonly - makes all properties readonly recursively
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object ? DeepReadonly<T[P]> : T[P];
};

// Make specific properties optional
type PartialBy<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

// Make specific properties required
type RequiredBy<T, K extends keyof T> = Omit<T, K> & Required<Pick<T, K>>;

// Extract function return type or never
type ReturnTypeOrNever<T> = T extends (...args: any[]) => infer R ? R : never;

// Extract array element type
type ArrayElement<T> = T extends (infer U)[] ? U : never;

// Extract promise type
type PromiseType<T> = T extends Promise<infer U> ? U : never;

// Usage examples
interface NestedConfig {
  database: {
    host: string;
    port: number;
    credentials: {
      username: string;
      password: string;
    };
  };
  api: {
    baseUrl: string;
    timeout: number;
  };
}

type PartialNestedConfig = DeepPartial<NestedConfig>;
type ReadonlyNestedConfig = DeepReadonly<NestedConfig>;
type PartialCredentials = PartialBy<NestedConfig, 'database'>;
```

## Conditional Types

### Basic Conditional Types

```typescript
// Basic conditional type
type IsString<T> = T extends string ? true : false;

type Test1 = IsString<string>; // true
type Test2 = IsString<number>; // false

// More complex conditional type
type NonNullable<T> = T extends null | undefined ? never : T;

type Test3 = NonNullable<string | null>; // string
type Test4 = NonNullable<number | undefined>; // number

// Conditional type with inference
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type Test5 = ReturnType<() => string>; // string
type Test6 = ReturnType<(x: number) => boolean>; // boolean
```

### Advanced Conditional Types

```typescript
// Extract function parameters
type Parameters<T> = T extends (...args: infer P) => any ? P : never;

// Extract constructor parameters
type ConstructorParameters<T> = T extends new (...args: infer P) => any ? P : never;

// Extract instance type
type InstanceType<T> = T extends new (...args: any[]) => infer R ? R : never;

// Check if type is array
type IsArray<T> = T extends any[] ? true : false;

// Get array element type
type ArrayElement<T> = T extends (infer U)[] ? U : never;

// Get promise type
type PromiseType<T> = T extends Promise<infer U> ? U : never;

// Check if type is function
type IsFunction<T> = T extends (...args: any[]) => any ? true : false;

// Get function overloads
type Overloads<T> = T extends {
  (...args: infer A1): infer R1;
  (...args: infer A2): infer R2;
  (...args: infer A3): infer R3;
  (...args: infer A4): infer R4;
} ? [A1, A2, A3, A4] : never;
```

### Conditional Type Distributivity

```typescript
// Distributive conditional types
type ToArray<T> = T extends any ? T[] : never;

type StringOrNumberArray = ToArray<string | number>;
// string[] | number[]

// Non-distributive conditional types
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;

type StringOrNumberArrayNonDist = ToArrayNonDist<string | number>;
// (string | number)[]

// Filter types
type Filter<T, U> = T extends U ? T : never;

type StringOrNumber = Filter<string | number | boolean, string | number>;
// string | number

// Exclude types
type Exclude<T, U> = T extends U ? never : T;

type NonString = Exclude<string | number | boolean, string>;
// number | boolean
```

## Template Literal Types

### Basic Template Literal Types

```typescript
// Basic template literal types
type EventName<T extends string> = `on${Capitalize<T>}`;
type EventHandler<T extends string> = `handle${Capitalize<T>}`;

type ClickEvent = EventName<"click">; // "onClick"
type ClickHandler = EventHandler<"click">; // "handleClick"

// More complex template literal types
type CSSProperty = "margin" | "padding" | "border";
type CSSDirection = "top" | "right" | "bottom" | "left";
type CSSPropertyWithDirection = `${CSSProperty}-${CSSDirection}`;

type MarginTop = CSSPropertyWithDirection; // "margin-top" | "padding-top" | "border-top" | etc.

// API endpoint types
type HTTPMethod = "GET" | "POST" | "PUT" | "DELETE";
type APIVersion = "v1" | "v2" | "v3";
type APIEndpoint<T extends string> = `/${APIVersion}/${T}`;

type UserEndpoint = APIEndpoint<"users">; // "/v1/users" | "/v2/users" | "/v3/users"
```

### Advanced Template Literal Types

```typescript
// String manipulation types
type Capitalize<S extends string> = S extends `${infer F}${infer R}` 
  ? `${Uppercase<F>}${R}` 
  : S;

type Uncapitalize<S extends string> = S extends `${infer F}${infer R}` 
  ? `${Lowercase<F>}${R}` 
  : S;

type Uppercase<S extends string> = S extends `${infer F}${infer R}` 
  ? `${Uppercase<F>}${Uppercase<R>}` 
  : S;

type Lowercase<S extends string> = S extends `${infer F}${infer R}` 
  ? `${Lowercase<F>}${Lowercase<R>}` 
  : S;

// Path manipulation
type Join<K, P> = K extends string | number
  ? P extends string | number
    ? K extends ""
      ? P
      : P extends ""
      ? K
      : `${K}.${P}`
    : never
  : never;

type Prev = [never, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, ...0[]];

type Paths<T, D extends number = 10> = [D] extends [never]
  ? never
  : T extends object
  ? {
      [K in keyof T]-?: K extends string | number
        ? `${K}` | Join<K, Paths<T[K], Prev[D]>>
        : never;
    }[keyof T]
  : "";

// Usage
interface User {
  id: number;
  name: string;
  address: {
    street: string;
    city: string;
    country: {
      code: string;
      name: string;
    };
  };
}

type UserPaths = Paths<User>;
// "id" | "name" | "address" | "address.street" | "address.city" | "address.country" | "address.country.code" | "address.country.name"
```

## Recursive Types

### Basic Recursive Types

```typescript
// Recursive type definition
type JSONValue = 
  | string
  | number
  | boolean
  | null
  | JSONValue[]
  | { [key: string]: JSONValue };

// Recursive type with constraints
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object ? DeepReadonly<T[P]> : T[P];
};

// Recursive type with depth limit
type DeepPartial<T, D extends number = 10> = [D] extends [never]
  ? never
  : T extends object
  ? {
      [P in keyof T]?: DeepPartial<T[P], Prev[D]>;
    }
  : T;
```

### Advanced Recursive Types

```typescript
// Tree structure
type TreeNode<T> = {
  value: T;
  children: TreeNode<T>[];
};

// Binary tree
type BinaryTreeNode<T> = {
  value: T;
  left: BinaryTreeNode<T> | null;
  right: BinaryTreeNode<T> | null;
};

// Linked list
type ListNode<T> = {
  value: T;
  next: ListNode<T> | null;
};

// Nested object paths
type NestedPaths<T, D extends number = 10> = [D] extends [never]
  ? never
  : T extends object
  ? {
      [K in keyof T]-?: K extends string | number
        ? `${K}` | (T[K] extends object ? `${K}.${NestedPaths<T[K], Prev[D]>}` : never)
        : never;
    }[keyof T]
  : "";

// Usage
interface Config {
  database: {
    host: string;
    port: number;
    credentials: {
      username: string;
      password: string;
    };
  };
  api: {
    baseUrl: string;
    timeout: number;
  };
}

type ConfigPaths = NestedPaths<Config>;
// "database" | "api" | "database.host" | "database.port" | "database.credentials" | "api.baseUrl" | "api.timeout" | "database.credentials.username" | "database.credentials.password"
```

## Branded Types

### Basic Branded Types

```typescript
// Branded type for type safety
type Brand<T, B> = T & { __brand: B };

type UserId = Brand<string, 'UserId'>;
type ProductId = Brand<string, 'ProductId'>;

// Type-safe ID functions
function createUserId(id: string): UserId {
  return id as UserId;
}

function createProductId(id: string): ProductId {
  return id as ProductId;
}

// Usage
const userId = createUserId('user-123');
const productId = createProductId('product-456');

// This will cause a TypeScript error
// const invalid: UserId = productId; // Error!
```

### Advanced Branded Types

```typescript
// Branded type with validation
type Validated<T, B> = T & { __brand: B; __validated: true };

type Email = Validated<string, 'Email'>;
type PhoneNumber = Validated<string, 'PhoneNumber'>;

// Validation functions
function validateEmail(email: string): email is Email {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

function validatePhoneNumber(phone: string): phone is PhoneNumber {
  return /^\d{10}$/.test(phone);
}

// Type-safe creation functions
function createEmail(email: string): Email {
  if (!validateEmail(email)) {
    throw new Error('Invalid email address');
  }
  return email as Email;
}

function createPhoneNumber(phone: string): PhoneNumber {
  if (!validatePhoneNumber(phone)) {
    throw new Error('Invalid phone number');
  }
  return phone as PhoneNumber;
}

// Usage
const email = createEmail('user@example.com');
const phone = createPhoneNumber('1234567890');
```

## Advanced Patterns

### Type-Safe Event System

```typescript
// Event system with type safety
type EventMap = {
  userCreated: { id: string; name: string; email: string };
  userUpdated: { id: string; changes: Partial<{ name: string; email: string }> };
  userDeleted: { id: string };
};

type EventHandler<T> = (data: T) => void;

class EventEmitter {
  private listeners: Map<keyof EventMap, EventHandler<any>[]> = new Map();

  on<K extends keyof EventMap>(
    event: K,
    handler: EventHandler<EventMap[K]>
  ): void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }
    this.listeners.get(event)!.push(handler);
  }

  emit<K extends keyof EventMap>(event: K, data: EventMap[K]): void {
    const handlers = this.listeners.get(event);
    if (handlers) {
      handlers.forEach(handler => handler(data));
    }
  }
}

// Usage
const emitter = new EventEmitter();

emitter.on('userCreated', (data) => {
  console.log(`User created: ${data.name} (${data.email})`);
});

emitter.emit('userCreated', { id: '1', name: 'Alice', email: 'alice@example.com' });
```

### Type-Safe Builder Pattern

```typescript
// Type-safe builder pattern
class QueryBuilder<T = {}> {
  private query: string = '';
  private params: any[] = [];

  select<K extends string>(fields: K[]): QueryBuilder<T & Record<K, any>> {
    this.query += `SELECT ${fields.join(', ')} `;
    return this as any;
  }

  from(table: string): QueryBuilder<T> {
    this.query += `FROM ${table} `;
    return this;
  }

  where<K extends string>(field: K, operator: string, value: any): QueryBuilder<T & Record<K, any>> {
    this.query += `WHERE ${field} ${operator} ? `;
    this.params.push(value);
    return this as any;
  }

  and<K extends string>(field: K, operator: string, value: any): QueryBuilder<T & Record<K, any>> {
    this.query += `AND ${field} ${operator} ? `;
    this.params.push(value);
    return this as any;
  }

  orderBy(field: string, direction: 'ASC' | 'DESC' = 'ASC'): QueryBuilder<T> {
    this.query += `ORDER BY ${field} ${direction} `;
    return this;
  }

  limit(count: number): QueryBuilder<T> {
    this.query += `LIMIT ${count} `;
    return this;
  }

  build(): { query: string; params: any[] } {
    return { query: this.query.trim(), params: this.params };
  }
}

// Usage
const query = new QueryBuilder()
  .select(['id', 'name', 'email'])
  .from('users')
  .where('age', '>', 18)
  .and('isActive', '=', true)
  .orderBy('name', 'ASC')
  .limit(10)
  .build();

console.log(query.query); // "SELECT id, name, email FROM users WHERE age > ? AND isActive = ? ORDER BY name ASC LIMIT 10"
console.log(query.params); // [18, true]
```

### Type-Safe State Machine

```typescript
// Type-safe state machine
type StateMachine<TState extends string, TEvent extends string> = {
  [K in TState]: {
    [E in TEvent]?: TState;
  };
};

type UserState = 'idle' | 'loading' | 'success' | 'error';
type UserEvent = 'fetch' | 'success' | 'error' | 'reset';

const userStateMachine: StateMachine<UserState, UserEvent> = {
  idle: {
    fetch: 'loading',
  },
  loading: {
    success: 'success',
    error: 'error',
  },
  success: {
    fetch: 'loading',
    reset: 'idle',
  },
  error: {
    fetch: 'loading',
    reset: 'idle',
  },
};

class StateMachineManager<TState extends string, TEvent extends string> {
  private currentState: TState;
  private stateMachine: StateMachine<TState, TEvent>;

  constructor(initialState: TState, stateMachine: StateMachine<TState, TEvent>) {
    this.currentState = initialState;
    this.stateMachine = stateMachine;
  }

  getCurrentState(): TState {
    return this.currentState;
  }

  canTransition(event: TEvent): boolean {
    const transitions = this.stateMachine[this.currentState];
    return event in transitions;
  }

  transition(event: TEvent): TState {
    if (!this.canTransition(event)) {
      throw new Error(`Cannot transition from ${this.currentState} with event ${event}`);
    }
    
    const transitions = this.stateMachine[this.currentState];
    this.currentState = transitions[event]!;
    return this.currentState;
  }
}

// Usage
const userStateManager = new StateMachineManager('idle', userStateMachine);

console.log(userStateManager.getCurrentState()); // 'idle'
console.log(userStateManager.canTransition('fetch')); // true

userStateManager.transition('fetch');
console.log(userStateManager.getCurrentState()); // 'loading'

userStateManager.transition('success');
console.log(userStateManager.getCurrentState()); // 'success'
```

## Exercises

1. **Implement a Type-Safe ORM**: Create a type-safe ORM with query building and relationship mapping.

2. **Build a Type-Safe Router**: Create a router with type-safe route parameters and query strings.

3. **Create a Type-Safe Validation Library**: Build a validation library with type-safe schema definitions.

4. **Implement a Type-Safe State Management**: Create a state management system with type-safe actions and reducers.

5. **Build a Type-Safe API Client**: Create an API client with type-safe request/response handling.

## Best Practices

1. **Use branded types** for type safety when dealing with primitive types
2. **Leverage conditional types** for complex type transformations
3. **Use template literal types** for string manipulation and validation
4. **Implement recursive types** carefully with depth limits
5. **Prefer composition over inheritance** in complex type systems
6. **Use utility types** to reduce code duplication
7. **Document complex types** with clear examples
8. **Test type definitions** with various edge cases

## Resources

- [TypeScript Handbook - Advanced Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html)
- [TypeScript Handbook - Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)
- [TypeScript Playground](https://www.typescriptlang.org/play)

---

## 🎓 Lesson

For a detailed, graduate-level lesson on advanced TypeScript concepts and type-level programming, please see the [**Advanced Concepts Lesson**](./LESSON.md).