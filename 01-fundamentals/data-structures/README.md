# TypeScript Data Structures

This section covers fundamental data structures in TypeScript, including arrays, objects, maps, sets, and custom data structures.

## Table of Contents

1. [Basic Data Types](#basic-data-types)
2. [Arrays and Tuples](#arrays-and-tuples)
3. [Objects and Interfaces](#objects-and-interfaces)
4. [Maps and Sets](#maps-and-sets)
5. [Custom Data Structures](#custom-data-structures)
6. [Advanced Patterns](#advanced-patterns)

## Basic Data Types

TypeScript provides several built-in data types that extend JavaScript's type system:

```typescript
// Primitive types
let name: string = "John";
let age: number = 30;
let isActive: boolean = true;
let data: null = null;
let value: undefined = undefined;

// Symbol type (ES6+)
let id: symbol = Symbol("id");

// BigInt type (ES2020+)
let bigNumber: bigint = 123456789012345678901234567890n;
```

## Arrays and Tuples

### Arrays

TypeScript arrays can be typed in multiple ways:

```typescript
// Array of numbers
let numbers: number[] = [1, 2, 3, 4, 5];

// Alternative syntax
let names: Array<string> = ["Alice", "Bob", "Charlie"];

// Mixed type arrays
let mixed: (string | number)[] = ["hello", 42, "world", 100];

// Readonly arrays
let readonlyNumbers: readonly number[] = [1, 2, 3, 4, 5];
```

### Tuples

Tuples allow you to express an array with a fixed number of elements where each element has a specific type:

```typescript
// Basic tuple
let person: [string, number] = ["Alice", 30];

// Named tuple (TypeScript 4.0+)
let coordinates: [x: number, y: number] = [10, 20];

// Optional tuple elements
let optionalTuple: [string, number?] = ["hello"];

// Rest elements in tuples
let tupleWithRest: [string, ...number[]] = ["hello", 1, 2, 3, 4];
```

## Objects and Interfaces

### Basic Object Types

```typescript
// Inline object type
let user: { name: string; age: number; email?: string } = {
  name: "Alice",
  age: 30,
  email: "alice@example.com"
};

// Optional properties
let config: { apiUrl: string; timeout?: number } = {
  apiUrl: "https://api.example.com"
};
```

### Interfaces

Interfaces provide a powerful way to define object shapes:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  isActive?: boolean; // Optional property
  readonly createdAt: Date; // Readonly property
}

// Interface extension
interface AdminUser extends User {
  permissions: string[];
  lastLogin?: Date;
}

// Interface implementation
class UserService implements User {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
  
  constructor(id: number, name: string, email: string) {
    this.id = id;
    this.name = name;
    this.email = email;
    this.createdAt = new Date();
  }
}
```

### Type Aliases

Type aliases provide an alternative to interfaces:

```typescript
// Basic type alias
type Status = "pending" | "approved" | "rejected";

// Object type alias
type Point = {
  x: number;
  y: number;
};

// Union types
type StringOrNumber = string | number;

// Intersection types
type UserWithPermissions = User & {
  permissions: string[];
};
```

## Maps and Sets

### Maps

Maps provide key-value storage with any type as keys:

```typescript
// Basic Map
let userMap = new Map<string, User>();
userMap.set("alice", { id: 1, name: "Alice", email: "alice@example.com" });
userMap.set("bob", { id: 2, name: "Bob", email: "bob@example.com" });

// Map with typed keys and values
let scores = new Map<string, number>();
scores.set("math", 95);
scores.set("science", 87);

// Map methods
console.log(userMap.has("alice")); // true
console.log(userMap.get("alice")); // User object
console.log(userMap.size); // 2

// Iterating over Map
for (let [key, value] of userMap) {
  console.log(`${key}: ${value.name}`);
}
```

### Sets

Sets store unique values of any type:

```typescript
// Basic Set
let numbers = new Set<number>();
numbers.add(1);
numbers.add(2);
numbers.add(2); // Duplicate, won't be added
console.log(numbers.size); // 2

// Set with initial values
let colors = new Set<string>(["red", "green", "blue"]);

// Set methods
colors.add("yellow");
colors.delete("red");
console.log(colors.has("green")); // true

// Converting Set to Array
let colorArray = Array.from(colors);
```

## Custom Data Structures

### Linked List

```typescript
class ListNode<T> {
  value: T;
  next: ListNode<T> | null = null;

  constructor(value: T) {
    this.value = value;
  }
}

class LinkedList<T> {
  private head: ListNode<T> | null = null;
  private size: number = 0;

  append(value: T): void {
    const newNode = new ListNode(value);
    
    if (!this.head) {
      this.head = newNode;
    } else {
      let current = this.head;
      while (current.next) {
        current = current.next;
      }
      current.next = newNode;
    }
    this.size++;
  }

  prepend(value: T): void {
    const newNode = new ListNode(value);
    newNode.next = this.head;
    this.head = newNode;
    this.size++;
  }

  remove(value: T): boolean {
    if (!this.head) return false;

    if (this.head.value === value) {
      this.head = this.head.next;
      this.size--;
      return true;
    }

    let current = this.head;
    while (current.next) {
      if (current.next.value === value) {
        current.next = current.next.next;
        this.size--;
        return true;
      }
      current = current.next;
    }
    return false;
  }

  find(value: T): ListNode<T> | null {
    let current = this.head;
    while (current) {
      if (current.value === value) {
        return current;
      }
      current = current.next;
    }
    return null;
  }

  getSize(): number {
    return this.size;
  }

  toArray(): T[] {
    const result: T[] = [];
    let current = this.head;
    while (current) {
      result.push(current.value);
      current = current.next;
    }
    return result;
  }
}
```

### Stack

```typescript
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }

  size(): number {
    return this.items.length;
  }

  clear(): void {
    this.items = [];
  }
}
```

### Queue

```typescript
class Queue<T> {
  private items: T[] = [];

  enqueue(item: T): void {
    this.items.push(item);
  }

  dequeue(): T | undefined {
    return this.items.shift();
  }

  front(): T | undefined {
    return this.items[0];
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }

  size(): number {
    return this.items.length;
  }

  clear(): void {
    this.items = [];
  }
}
```

### Binary Search Tree

```typescript
class TreeNode<T> {
  value: T;
  left: TreeNode<T> | null = null;
  right: TreeNode<T> | null = null;

  constructor(value: T) {
    this.value = value;
  }
}

class BinarySearchTree<T> {
  private root: TreeNode<T> | null = null;

  insert(value: T): void {
    const newNode = new TreeNode(value);
    
    if (!this.root) {
      this.root = newNode;
      return;
    }

    this.insertNode(this.root, newNode);
  }

  private insertNode(node: TreeNode<T>, newNode: TreeNode<T>): void {
    if (newNode.value < node.value) {
      if (!node.left) {
        node.left = newNode;
      } else {
        this.insertNode(node.left, newNode);
      }
    } else {
      if (!node.right) {
        node.right = newNode;
      } else {
        this.insertNode(node.right, newNode);
      }
    }
  }

  search(value: T): boolean {
    return this.searchNode(this.root, value);
  }

  private searchNode(node: TreeNode<T> | null, value: T): boolean {
    if (!node) return false;
    
    if (value === node.value) return true;
    if (value < node.value) return this.searchNode(node.left, value);
    return this.searchNode(node.right, value);
  }

  inOrderTraversal(): T[] {
    const result: T[] = [];
    this.inOrder(this.root, result);
    return result;
  }

  private inOrder(node: TreeNode<T> | null, result: T[]): void {
    if (node) {
      this.inOrder(node.left, result);
      result.push(node.value);
      this.inOrder(node.right, result);
    }
  }
}
```

## Advanced Patterns

### Generic Data Structures

```typescript
// Generic container
class Container<T> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
  }

  get(index: number): T | undefined {
    return this.items[index];
  }

  getAll(): T[] {
    return [...this.items];
  }

  remove(item: T): boolean {
    const index = this.items.indexOf(item);
    if (index > -1) {
      this.items.splice(index, 1);
      return true;
    }
    return false;
  }
}

// Usage
const stringContainer = new Container<string>();
stringContainer.add("hello");
stringContainer.add("world");

const numberContainer = new Container<number>();
numberContainer.add(1);
numberContainer.add(2);
```

### Discriminated Unions

```typescript
// Define different types of nodes
type TextNode = {
  type: "text";
  content: string;
};

type ImageNode = {
  type: "image";
  src: string;
  alt: string;
};

type LinkNode = {
  type: "link";
  href: string;
  text: string;
};

type Node = TextNode | ImageNode | LinkNode;

// Type-safe processing
function processNode(node: Node): string {
  switch (node.type) {
    case "text":
      return node.content;
    case "image":
      return `<img src="${node.src}" alt="${node.alt}" />`;
    case "link":
      return `<a href="${node.href}">${node.text}</a>`;
    default:
      // TypeScript ensures this is never reached
      const _exhaustive: never = node;
      return _exhaustive;
  }
}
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

// Usage examples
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

## Exercises

1. **Implement a Hash Table**: Create a generic hash table with collision resolution using chaining.

2. **Create a Priority Queue**: Implement a priority queue where elements are ordered by priority.

3. **Build a Trie**: Create a trie data structure for efficient string searching and prefix matching.

4. **Implement a Graph**: Build both directed and undirected graph implementations with adjacency list representation.

5. **Create a LRU Cache**: Implement a Least Recently Used cache with O(1) operations.

## Best Practices

1. **Use appropriate data structures** for your use case
2. **Leverage TypeScript's type system** for better code safety
3. **Consider performance implications** of different data structures
4. **Use generics** to create reusable, type-safe components
5. **Prefer immutability** where possible to avoid side effects
6. **Document complex data structures** with clear interfaces and examples

## Resources

- [TypeScript Handbook - Basic Types](https://www.typescriptlang.org/docs/handbook/basic-types.html)
- [TypeScript Handbook - Advanced Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html)
- [MDN Web Docs - Data Structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)

---

## 🎓 Lesson

For a detailed, graduate-level lesson on the concepts and architectural decisions behind these data structures, please see the [**Data Structures Lesson**](./LESSON.md).