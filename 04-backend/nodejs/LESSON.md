# 🎓 Lesson: Node.js - The JavaScript Runtime Revolution

Welcome to the comprehensive study of Node.js, the revolutionary JavaScript runtime that transformed server-side development and enabled JavaScript to become a full-stack language. This lesson will elevate your understanding from basic runtime concepts to architecting high-performance, scalable TypeScript applications on the Node.js platform.

## The Philosophy: JavaScript Everywhere

Node.js's core innovation lies in bringing Google's V8 JavaScript engine to the server, combined with an event-driven, non-blocking I/O model that makes it lightweight and efficient. This enables developers to use JavaScript across the entire technology stack while achieving exceptional performance for I/O-intensive applications.

## Core Architecture Principles

### 1. Event Loop Mastery

The Node.js event loop is the heart of its performance characteristics:

```typescript
import { performance } from 'node:perf_hooks';
import { setImmediate, setTimeout } from 'node:timers';

// Understanding event loop phases
console.log('=== Event Loop Demo ===');

// 1. Timer phase
setTimeout(() => {
  console.log('Timer: setTimeout');
}, 0);

// 2. Pending callbacks phase
setImmediate(() => {
  console.log('Check: setImmediate');
});

// 3. Poll phase
process.nextTick(() => {
  console.log('Next Tick: High Priority');
});

// 4. Promise microtasks
Promise.resolve().then(() => {
  console.log('Promise: Microtask');
});

// Monitoring event loop utilization
setImmediate(() => {
  const elu = performance.eventLoopUtilization();
  console.log('Event Loop Utilization:', {
    idle: elu.idle,
    active: elu.active,
    utilization: elu.utilization,
  });
});
```

### 2. Asynchronous Programming Patterns

**Modern Async/Await with Error Handling:**
```typescript
import { readFile, writeFile, access } from 'node:fs/promises';
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { Transform } from 'node:stream';

class FileProcessor {
  private readonly inputPath: string;
  private readonly outputPath: string;

  constructor(inputPath: string, outputPath: string) {
    this.inputPath = inputPath;
    this.outputPath = outputPath;
  }

  async processFile(): Promise<void> {
    try {
      // Check file accessibility
      await access(this.inputPath);
      
      // Process large files with streams
      await this.processWithStreams();
      
      console.log('File processing completed successfully');
    } catch (error) {
      if (error instanceof Error) {
        throw new Error(`File processing failed: ${error.message}`);
      }
      throw error;
    }
  }

  private async processWithStreams(): Promise<void> {
    const transformStream = new Transform({
      objectMode: false,
      transform(chunk: Buffer, encoding, callback) {
        // Transform data (e.g., uppercase)
        const transformed = chunk.toString().toUpperCase();
        callback(null, Buffer.from(transformed));
      },
    });

    await pipeline(
      createReadStream(this.inputPath, { encoding: 'utf8' }),
      transformStream,
      createWriteStream(this.outputPath)
    );
  }
}
```

### 3. Streams and Advanced I/O

**Custom Readable Stream:**
```typescript
import { Readable, Transform, Writable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

class DataGenerator extends Readable {
  private current = 0;
  private readonly max: number;

  constructor(max: number, options?: any) {
    super({ objectMode: true, ...options });
    this.max = max;
  }

  _read(): void {
    if (this.current < this.max) {
      const data = {
        id: this.current,
        timestamp: Date.now(),
        value: Math.random(),
      };
      this.push(data);
      this.current++;
    } else {
      this.push(null); // End of stream
    }
  }
}

class DataTransformer extends Transform {
  constructor(options?: any) {
    super({ objectMode: true, ...options });
  }

  _transform(chunk: any, encoding: string, callback: Function): void {
    try {
      const transformed = {
        ...chunk,
        processed: true,
        processedAt: new Date().toISOString(),
      };
      callback(null, transformed);
    } catch (error) {
      callback(error);
    }
  }
}

// Stream pipeline usage
async function processData() {
  try {
    await pipeline(
      new DataGenerator(1000),
      new DataTransformer(),
      new DataProcessor()
    );
    console.log('Pipeline completed successfully');
  } catch (error) {
    console.error('Pipeline error:', error);
  }
}
```

## Advanced Node.js Patterns

### 1. Event-Driven Architecture

**Custom EventEmitter with Async Context:**
```typescript
import { EventEmitterAsyncResource } from 'node:events';

class AsyncEventProcessor extends EventEmitterAsyncResource {
  private readonly processingQueue = new Map<string, any>();

  constructor() {
    super({ name: 'AsyncEventProcessor', captureRejections: true });
  }

  async processEvent(eventName: string, data: any): Promise<void> {
    const eventId = `${eventName}-${Date.now()}`;
    
    try {
      this.processingQueue.set(eventId, data);
      
      // Emit event in async context
      this.emit('processing', { eventId, eventName, data });
      
      // Simulate async processing
      await this.simulateAsyncWork(data);
      
      this.emit('completed', { eventId, result: `Processed ${eventName}` });
    } catch (error) {
      this.emit('error', { eventId, error });
    } finally {
      this.processingQueue.delete(eventId);
    }
  }

  private async simulateAsyncWork(data: any): Promise<void> {
    return new Promise((resolve) => {
      setImmediate(() => {
        setTimeout(resolve, Math.random() * 100);
      });
    });
  }

  // Handle promise rejections
  [Symbol.for('nodejs.rejection')](err: Error, eventName: string) {
    console.error(`Unhandled rejection in ${eventName}:`, err);
  }
}
```

### 2. Worker Threads for CPU-Intensive Tasks

**Worker Pool Implementation:**
```typescript
import { Worker, isMainThread, parentPort, workerData } from 'node:worker_threads';
import { cpus } from 'node:os';

interface WorkerTask {
  id: string;
  data: number[];
  operation: 'sum' | 'average' | 'sort';
}

class WorkerPool {
  private workers: Worker[] = [];
  private taskQueue: WorkerTask[] = [];

  constructor(private readonly poolSize = cpus().length) {
    this.initializeWorkers();
  }

  private initializeWorkers(): void {
    for (let i = 0; i < this.poolSize; i++) {
      const worker = new Worker(__filename, {
        workerData: { workerId: i }
      });

      worker.on('message', (result) => {
        console.log(`Worker ${i} completed task:`, result);
        this.processNextTask(worker);
      });

      this.workers.push(worker);
    }
  }

  async executeTask(task: WorkerTask): Promise<any> {
    const availableWorker = this.workers[0];
    availableWorker.postMessage(task);
  }

  private processNextTask(worker: Worker): void {
    if (this.taskQueue.length > 0) {
      const task = this.taskQueue.shift()!;
      worker.postMessage(task);
    }
  }
}
```

### 3. Memory Management and Performance

**Memory Usage Monitoring:**
```typescript
import { performance } from 'node:perf_hooks';

class MemoryMonitor {
  getMemoryUsage(): NodeJS.MemoryUsage {
    return process.memoryUsage();
  }

  getResourceUsage(): NodeJS.ResourceUsage {
    return process.resourceUsage();
  }

  logMemoryStats(): void {
    const memory = this.getMemoryUsage();
    
    console.log('Memory Usage:', {
      rss: `${Math.round(memory.rss / 1024 / 1024)} MB`,
      heapTotal: `${Math.round(memory.heapTotal / 1024 / 1024)} MB`,
      heapUsed: `${Math.round(memory.heapUsed / 1024 / 1024)} MB`,
      external: `${Math.round(memory.external / 1024 / 1024)} MB`,
    });
  }

  async performMemoryIntensiveTask(): Promise<number> {
    // Simulate memory-intensive operations
    const largeArray = new Array(1000000).fill(0).map(() => ({
      id: Math.random(),
      data: new Array(100).fill(Math.random()),
    }));

    // Process data
    const processed = largeArray.map(item => ({
      ...item,
      processed: true,
      sum: item.data.reduce((a, b) => a + b, 0),
    }));

    this.logMemoryStats();

    // Force garbage collection if available
    if (global.gc) {
      global.gc();
      console.log('Garbage collection triggered');
      this.logMemoryStats();
    }

    return processed.length;
  }
}
```

## Production Optimization

### 1. Cluster Mode for Scalability

```typescript
import cluster from 'node:cluster';
import { cpus } from 'node:os';
import process from 'node:process';

const numCPUs = cpus().length;

if (cluster.isPrimary) {
  console.log(`Primary ${process.pid} is running`);

  // Fork workers
  for (let i = 0; i < numCPUs; i++) {
    const worker = cluster.fork();
    
    worker.on('message', (msg) => {
      console.log(`Message from worker ${worker.process.pid}:`, msg);
    });
  }

  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died`);
    console.log('Starting a new worker');
    cluster.fork();
  });
} else {
  // Worker process
  console.log(`Worker ${process.pid} started`);
}
```

### 2. Process Management and Health Monitoring

```typescript
import { EventEmitter } from 'node:events';

class ProcessManager extends EventEmitter {
  private healthChecks = new Map<string, Function>();
  private isShuttingDown = false;

  constructor() {
    super();
    this.setupGracefulShutdown();
    this.setupHealthChecks();
  }

  private setupGracefulShutdown(): void {
    const signals: NodeJS.Signals[] = ['SIGTERM', 'SIGINT'];
    
    signals.forEach((signal) => {
      process.on(signal, async () => {
        console.log(`Received ${signal}, starting graceful shutdown`);
        await this.gracefulShutdown();
      });
    });

    process.on('uncaughtException', (error) => {
      console.error('Uncaught Exception:', error);
      process.exit(1);
    });

    process.on('unhandledRejection', (reason) => {
      console.error('Unhandled Rejection:', reason);
    });
  }

  private setupHealthChecks(): void {
    // Memory usage check
    this.addHealthCheck('memory', () => {
      const memory = process.memoryUsage();
      const heapUsedMB = memory.heapUsed / 1024 / 1024;
      
      return {
        heapUsed: `${heapUsedMB.toFixed(2)} MB`,
        healthy: heapUsedMB < 1024,
      };
    });
  }

  addHealthCheck(name: string, check: Function): void {
    this.healthChecks.set(name, check);
  }

  async getHealthStatus(): Promise<any> {
    const status: any = {
      status: 'healthy',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      checks: {},
    };

    for (const [name, check] of this.healthChecks) {
      try {
        const result = await check();
        status.checks[name] = result;
        
        if (result.healthy === false) {
          status.status = 'unhealthy';
        }
      } catch (error) {
        status.checks[name] = {
          healthy: false,
          error: error instanceof Error ? error.message : 'Unknown error',
        };
        status.status = 'unhealthy';
      }
    }

    return status;
  }

  private async gracefulShutdown(): Promise<void> {
    if (this.isShuttingDown) return;
    this.isShuttingDown = true;

    console.log('Starting graceful shutdown...');
    this.emit('shutdown:start');

    try {
      // Give ongoing requests time to complete
      await new Promise(resolve => setTimeout(resolve, 5000));
      
      this.emit('shutdown:complete');
      console.log('Graceful shutdown completed');
      process.exit(0);
    } catch (error) {
      console.error('Error during shutdown:', error);
      process.exit(1);
    }
  }
}
```

## Conclusion: Mastering the Node.js Runtime

Node.js represents the foundation of modern JavaScript server-side development, enabling high-performance, scalable applications through its event-driven architecture. By mastering Node.js's advanced features—from the event loop and streams to worker threads and cluster management—you gain the ability to architect systems that handle massive concurrent loads while maintaining excellent performance characteristics.

The investment in deep Node.js knowledge pays dividends in application performance, scalability, and maintainability. As applications grow in complexity, understanding Node.js's runtime characteristics becomes essential for building robust, production-ready systems.

For the most current documentation, performance best practices, and emerging features, consult **Context7** and the official Node.js documentation. The platform continues to evolve, incorporating the latest advances in JavaScript runtime optimization and system integration.