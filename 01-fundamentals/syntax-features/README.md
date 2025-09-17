# TypeScript Syntax and Features

This section covers TypeScript's syntax features, type system, and modern language capabilities.

## Table of Contents

1. [Type Annotations](#type-annotations)
2. [Functions](#functions)
3. [Classes and Inheritance](#classes-and-inheritance)
4. [Modules and Namespaces](#modules-and-namespaces)
5. [Advanced Types](#advanced-types)
6. [Decorators](#decorators)
7. [Modern Features](#modern-features)

## Type Annotations

### Basic Type Annotations

```typescript
// Variable type annotations
let name: string = "Alice";
let age: number = 30;
let isActive: boolean = true;
let data: any = "anything";

// Function parameter and return types
function greet(name: string): string {
  return `Hello, ${name}!`;
}

// Array type annotations
let numbers: number[] = [1, 2, 3, 4, 5];
let names: Array<string> = ["Alice", "Bob", "Charlie"];

// Object type annotations
let user: { name: string; age: number } = {
  name: "Alice",
  age: 30
};
```

### Union and Intersection Types

```typescript
// Union types (either/or)
let id: string | number = "abc123";
id = 123; // Also valid

// Intersection types (both)
type User = {
  name: string;
  age: number;
};

type Employee = {
  id: number;
  department: string;
};

type UserEmployee = User & Employee;

let userEmployee: UserEmployee = {
  name: "Alice",
  age: 30,
  id: 1,
  department: "Engineering"
};
```

### Literal Types

```typescript
// String literal types
type Status = "pending" | "approved" | "rejected";
let currentStatus: Status = "pending";

// Numeric literal types
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
let roll: DiceRoll = 3;

// Boolean literal types
type TrueOnly = true;
let isTrue: TrueOnly = true;
```

## Functions

### Function Declarations and Expressions

```typescript
// Function declaration with types
function add(a: number, b: number): number {
  return a + b;
}

// Function expression
const multiply = (a: number, b: number): number => {
  return a * b;
};

// Arrow function with implicit return
const divide = (a: number, b: number): number => a / b;
```

### Optional and Default Parameters

```typescript
// Optional parameters
function greet(name: string, title?: string): string {
  return title ? `${title} ${name}` : name;
}

// Default parameters
function createUser(name: string, age: number = 18): User {
  return { name, age };
}

// Rest parameters
function sum(...numbers: number[]): number {
  return numbers.reduce((total, num) => total + num, 0);
}
```

### Function Overloads

```typescript
// Function overloads
function process(value: string): string;
function process(value: number): number;
function process(value: string | number): string | number {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return value * 2;
}

// Usage
const result1 = process("hello"); // string
const result2 = process(42); // number
```

### Generic Functions

```typescript
// Generic function
function identity<T>(arg: T): T {
  return arg;
}

// Usage with explicit type
let output1 = identity<string>("hello");
let output2 = identity<number>(42);

// Usage with type inference
let output3 = identity("hello"); // T is inferred as string
let output4 = identity(42); // T is inferred as number

// Generic function with constraints
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

let user = { name: "Alice", age: 30 };
let name = getProperty(user, "name"); // string
let age = getProperty(user, "age"); // number
```

## Classes and Inheritance

### Basic Classes

```typescript
class Person {
  // Properties
  name: string;
  age: number;
  
  // Constructor
  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
  
  // Methods
  greet(): string {
    return `Hello, I'm ${this.name}`;
  }
  
  // Getter
  get info(): string {
    return `${this.name} is ${this.age} years old`;
  }
  
  // Setter
  set newAge(age: number) {
    if (age >= 0) {
      this.age = age;
    }
  }
}
```

### Access Modifiers

```typescript
class BankAccount {
  public accountNumber: string; // Public (default)
  private balance: number; // Private
  protected owner: string; // Protected
  
  constructor(accountNumber: string, owner: string, initialBalance: number = 0) {
    this.accountNumber = accountNumber;
    this.owner = owner;
    this.balance = initialBalance;
  }
  
  public deposit(amount: number): void {
    if (amount > 0) {
      this.balance += amount;
    }
  }
  
  public withdraw(amount: number): boolean {
    if (amount > 0 && amount <= this.balance) {
      this.balance -= amount;
      return true;
    }
    return false;
  }
  
  public getBalance(): number {
    return this.balance;
  }
}
```

### Inheritance

```typescript
// Base class
class Animal {
  protected name: string;
  
  constructor(name: string) {
    this.name = name;
  }
  
  public speak(): string {
    return `${this.name} makes a sound`;
  }
}

// Derived class
class Dog extends Animal {
  private breed: string;
  
  constructor(name: string, breed: string) {
    super(name); // Call parent constructor
    this.breed = breed;
  }
  
  public speak(): string {
    return `${this.name} barks`;
  }
  
  public getBreed(): string {
    return this.breed;
  }
}

// Usage
let dog = new Dog("Buddy", "Golden Retriever");
console.log(dog.speak()); // "Buddy barks"
```

### Abstract Classes

```typescript
// Abstract class
abstract class Shape {
  protected color: string;
  
  constructor(color: string) {
    this.color = color;
  }
  
  // Abstract method (must be implemented by subclasses)
  abstract getArea(): number;
  
  // Concrete method
  public getColor(): string {
    return this.color;
  }
}

// Concrete implementation
class Circle extends Shape {
  private radius: number;
  
  constructor(color: string, radius: number) {
    super(color);
    this.radius = radius;
  }
  
  getArea(): number {
    return Math.PI * this.radius * this.radius;
  }
}

class Rectangle extends Shape {
  private width: number;
  private height: number;
  
  constructor(color: string, width: number, height: number) {
    super(color);
    this.width = width;
    this.height = height;
  }
  
  getArea(): number {
    return this.width * this.height;
  }
}
```

### Interfaces

```typescript
// Basic interface
interface Drawable {
  draw(): void;
}

// Interface with optional properties
interface Config {
  apiUrl: string;
  timeout?: number;
  retries?: number;
}

// Interface extending another interface
interface DrawableShape extends Drawable {
  color: string;
  getArea(): number;
}

// Interface for function types
interface SearchFunction {
  (source: string, subString: string): boolean;
}

// Interface for indexable types
interface StringArray {
  [index: number]: string;
}

// Interface for class types
interface ClockInterface {
  currentTime: Date;
  setTime(d: Date): void;
}

class Clock implements ClockInterface {
  currentTime: Date = new Date();
  
  setTime(d: Date): void {
    this.currentTime = d;
  }
}
```

## Modules and Namespaces

### ES6 Modules

```typescript
// math.ts
export function add(a: number, b: number): number {
  return a + b;
}

export function subtract(a: number, b: number): number {
  return a - b;
}

// Default export
export default class Calculator {
  add(a: number, b: number): number {
    return a + b;
  }
}

// Re-exporting
export { add as plus, subtract as minus } from './math';

// Importing
import Calculator, { add, subtract } from './math';
import * as MathUtils from './math';
import { add as plus } from './math';
```

### Namespaces

```typescript
// namespace.ts
namespace Geometry {
  export interface Point {
    x: number;
    y: number;
  }
  
  export class Circle {
    constructor(public center: Point, public radius: number) {}
    
    getArea(): number {
      return Math.PI * this.radius * this.radius;
    }
  }
  
  export class Rectangle {
    constructor(public topLeft: Point, public bottomRight: Point) {}
    
    getArea(): number {
      const width = this.bottomRight.x - this.topLeft.x;
      const height = this.bottomRight.y - this.topLeft.y;
      return width * height;
    }
  }
}

// Usage
let circle = new Geometry.Circle({ x: 0, y: 0 }, 5);
let rectangle = new Geometry.Rectangle({ x: 0, y: 0 }, { x: 10, y: 10 });
```

## Advanced Types

### Conditional Types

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

### Mapped Types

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

// Usage
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type UserProfile = Pick<User, "id" | "name" | "email">;
type CreateUser = Omit<User, "id">;
type UpdateUser = Partial<Omit<User, "id">>;
```

### Template Literal Types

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
```

## Decorators

### Class Decorators

```typescript
// Class decorator
function sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

@sealed
class BugReport {
  type = "report";
  title: string;
  
  constructor(t: string) {
    this.title = t;
  }
}
```

### Method Decorators

```typescript
// Method decorator
function enumerable(value: boolean) {
  return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
    descriptor.enumerable = value;
  };
}

class Greeter {
  greeting: string;
  
  constructor(message: string) {
    this.greeting = message;
  }
  
  @enumerable(false)
  greet() {
    return "Hello, " + this.greeting;
  }
}
```

### Property Decorators

```typescript
// Property decorator
function format(formatString: string) {
  return function (target: any, propertyKey: string) {
    let value = target[propertyKey];
    
    const getter = function() {
      return value;
    };
    
    const setter = function(newVal: any) {
      value = newVal;
    };
    
    Object.defineProperty(target, propertyKey, {
      get: getter,
      set: setter,
      enumerable: true,
      configurable: true
    });
  };
}

class User {
  @format("Hello, %s!")
  name: string;
  
  constructor(name: string) {
    this.name = name;
  }
}
```

## Modern Features

### Optional Chaining

```typescript
// Optional chaining operator
let user = {
  name: "Alice",
  address: {
    street: "123 Main St",
    city: "New York"
  }
};

// Safe property access
let street = user?.address?.street; // "123 Main St"
let zipCode = user?.address?.zipCode; // undefined

// Safe method calls
let result = user?.getName?.(); // undefined if getName doesn't exist

// Safe array access
let firstItem = user?.hobbies?.[0]; // undefined if hobbies doesn't exist
```

### Nullish Coalescing

```typescript
// Nullish coalescing operator
let name = user?.name ?? "Anonymous";
let age = user?.age ?? 0;
let isActive = user?.isActive ?? false;

// Difference from logical OR
let count = 0;
let result1 = count || 10; // 10 (falsy)
let result2 = count ?? 10; // 0 (nullish)
```

### Private Fields

```typescript
class BankAccount {
  #balance: number = 0; // Private field
  #accountNumber: string; // Private field
  
  constructor(accountNumber: string) {
    this.#accountNumber = accountNumber;
  }
  
  deposit(amount: number): void {
    this.#balance += amount;
  }
  
  getBalance(): number {
    return this.#balance;
  }
  
  // Private method
  #validateAmount(amount: number): boolean {
    return amount > 0;
  }
}
```

### Top-level await

```typescript
// Top-level await (ES2022)
const data = await fetch('https://api.example.com/data');
const json = await data.json();
console.log(json);

// In modules
export const config = await import('./config.js');
```

## Exercises

1. **Create a Generic Repository**: Implement a generic repository pattern for data access.

2. **Build a Type-Safe Event System**: Create an event emitter with type-safe event handling.

3. **Implement a Builder Pattern**: Create a type-safe builder for complex objects.

4. **Create a Plugin System**: Build a plugin architecture with type safety.

5. **Implement a State Machine**: Create a type-safe state machine using TypeScript's type system.

## Best Practices

1. **Use strict type checking** with `strict: true` in tsconfig.json
2. **Prefer interfaces over type aliases** for object shapes
3. **Use readonly** for immutable data
4. **Leverage union types** for better type safety
5. **Use generic constraints** to limit generic types
6. **Avoid `any` type** - use `unknown` instead when necessary
7. **Use type guards** for runtime type checking
8. **Prefer composition over inheritance** when possible

## Resources

- [TypeScript Playground](https://www.typescriptlang.org/play)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)

---

## 🎓 Lesson

For a detailed, graduate-level lesson on the concepts and architectural decisions behind TypeScript's syntax and features, please see the [**Syntax and Features Lesson**](./LESSON.md).