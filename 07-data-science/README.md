# Data Science with TypeScript

This section covers data science and machine learning with TypeScript, including data processing, visualization, and ML libraries.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Data Processing](#data-processing)
3. [Data Visualization](#data-visualization)
4. [Machine Learning](#machine-learning)
5. [Statistical Analysis](#statistical-analysis)
6. [Time Series Analysis](#time-series-analysis)
7. [Best Practices](#best-practices)

## Getting Started

### Installation

```bash
# Install core data science packages
npm install ml-matrix ml-kmeans ml-regression-multivariate-linear
npm install simple-statistics d3-scale d3-array
npm install @tensorflow/tfjs-node @tensorflow/tfjs
npm install plotly.js-dist-min

# Install TypeScript types
npm install -D @types/d3-scale @types/d3-array
```

### Basic Setup

```typescript
// src/data-science/setup.ts
import * as tf from '@tensorflow/tfjs-node'

// Configure TensorFlow
tf.setBackend('cpu') // or 'gpu' if available

export class DataScienceSetup {
  static async initialize() {
    console.log('TensorFlow.js version:', tf.version.tfjs)
    console.log('Backend:', tf.getBackend())
  }
}
```

## Data Processing

### Data Loading and Cleaning

```typescript
// src/data-science/dataProcessor.ts
import { Matrix } from 'ml-matrix'
import * as ss from 'simple-statistics'

export interface DataPoint {
  id: string
  features: number[]
  label?: number
  metadata?: Record<string, any>
}

export class DataProcessor {
  private data: DataPoint[] = []
  private features: string[] = []

  constructor(features: string[]) {
    this.features = features
  }

  loadFromCSV(csvData: string): void {
    const lines = csvData.trim().split('\n')
    const headers = lines[0].split(',')
    
    this.data = lines.slice(1).map((line, index) => {
      const values = line.split(',')
      const features = values.slice(0, -1).map(Number)
      const label = values[values.length - 1] ? Number(values[values.length - 1]) : undefined
      
      return {
        id: `point_${index}`,
        features,
        label,
        metadata: {}
      }
    })
  }

  loadFromJSON(jsonData: any[]): void {
    this.data = jsonData.map((item, index) => ({
      id: item.id || `point_${index}`,
      features: this.features.map(feature => item[feature] || 0),
      label: item.label,
      metadata: item.metadata || {}
    }))
  }

  cleanData(): void {
    this.data = this.data.filter(point => 
      point.features.every(feature => !isNaN(feature) && isFinite(feature))
    )
  }

  normalizeFeatures(): void {
    const featureCount = this.features.length
    
    for (let i = 0; i < featureCount; i++) {
      const values = this.data.map(point => point.features[i])
      const mean = ss.mean(values)
      const std = ss.standardDeviation(values)
      
      this.data.forEach(point => {
        point.features[i] = (point.features[i] - mean) / std
      })
    }
  }

  getFeatureMatrix(): Matrix {
    const matrixData = this.data.map(point => point.features)
    return new Matrix(matrixData)
  }

  getLabels(): number[] {
    return this.data.map(point => point.label || 0)
  }

  getData(): DataPoint[] {
    return this.data
  }

  getFeatureStatistics(): Record<string, any> {
    const featureCount = this.features.length
    const stats: Record<string, any> = {}

    for (let i = 0; i < featureCount; i++) {
      const values = this.data.map(point => point.features[i])
      stats[this.features[i]] = {
        mean: ss.mean(values),
        median: ss.median(values),
        std: ss.standardDeviation(values),
        min: ss.min(values),
        max: ss.max(values),
        q1: ss.quantile(values, 0.25),
        q3: ss.quantile(values, 0.75)
      }
    }

    return stats
  }
}
```

### Feature Engineering

```typescript
// src/data-science/featureEngineering.ts
import { Matrix } from 'ml-matrix'
import * as ss from 'simple-statistics'

export class FeatureEngineering {
  static createPolynomialFeatures(data: Matrix, degree: number): Matrix {
    const rows = data.rows
    const cols = data.columns
    const newCols = cols * degree
    
    const result = new Matrix(rows, newCols)
    
    for (let i = 0; i < rows; i++) {
      let newColIndex = 0
      
      for (let d = 1; d <= degree; d++) {
        for (let j = 0; j < cols; j++) {
          result.set(i, newColIndex, Math.pow(data.get(i, j), d))
          newColIndex++
        }
      }
    }
    
    return result
  }

  static createInteractionFeatures(data: Matrix): Matrix {
    const rows = data.rows
    const cols = data.columns
    const newCols = cols + (cols * (cols - 1)) / 2
    
    const result = new Matrix(rows, newCols)
    
    // Copy original features
    for (let i = 0; i < rows; i++) {
      for (let j = 0; j < cols; j++) {
        result.set(i, j, data.get(i, j))
      }
    }
    
    // Add interaction features
    let newColIndex = cols
    for (let i = 0; i < cols; i++) {
      for (let j = i + 1; j < cols; j++) {
        for (let k = 0; k < rows; k++) {
          result.set(k, newColIndex, data.get(k, i) * data.get(k, j))
        }
        newColIndex++
      }
    }
    
    return result
  }

  static createBinningFeatures(data: Matrix, bins: number): Matrix {
    const rows = data.rows
    const cols = data.columns
    const result = new Matrix(rows, cols)
    
    for (let j = 0; j < cols; j++) {
      const values = []
      for (let i = 0; i < rows; i++) {
        values.push(data.get(i, j))
      }
      
      const min = ss.min(values)
      const max = ss.max(values)
      const binWidth = (max - min) / bins
      
      for (let i = 0; i < rows; i++) {
        const bin = Math.min(Math.floor((data.get(i, j) - min) / binWidth), bins - 1)
        result.set(i, j, bin)
      }
    }
    
    return result
  }

  static createLagFeatures(data: Matrix, lags: number[]): Matrix {
    const rows = data.rows
    const cols = data.columns
    const newCols = cols * (1 + lags.length)
    
    const result = new Matrix(rows, newCols)
    
    // Copy original features
    for (let i = 0; i < rows; i++) {
      for (let j = 0; j < cols; j++) {
        result.set(i, j, data.get(i, j))
      }
    }
    
    // Add lag features
    let newColIndex = cols
    for (const lag of lags) {
      for (let j = 0; j < cols; j++) {
        for (let i = 0; i < rows; i++) {
          if (i >= lag) {
            result.set(i, newColIndex, data.get(i - lag, j))
          } else {
            result.set(i, newColIndex, 0)
          }
        }
        newColIndex++
      }
    }
    
    return result
  }
}
```

## Data Visualization

### Chart Generation

```typescript
// src/data-science/visualization.ts
import * as Plotly from 'plotly.js-dist-min'

export class DataVisualization {
  static createScatterPlot(
    data: { x: number[]; y: number[]; labels?: string[] },
    title: string = 'Scatter Plot'
  ): void {
    const trace = {
      x: data.x,
      y: data.y,
      mode: 'markers' as const,
      type: 'scatter' as const,
      text: data.labels,
      marker: {
        size: 8,
        color: data.labels ? data.labels : 'blue'
      }
    }

    const layout = {
      title,
      xaxis: { title: 'X' },
      yaxis: { title: 'Y' }
    }

    Plotly.newPlot('plot', [trace], layout)
  }

  static createHistogram(
    data: number[],
    title: string = 'Histogram',
    bins: number = 30
  ): void {
    const trace = {
      x: data,
      type: 'histogram' as const,
      nbinsx: bins
    }

    const layout = {
      title,
      xaxis: { title: 'Value' },
      yaxis: { title: 'Frequency' }
    }

    Plotly.newPlot('plot', [trace], layout)
  }

  static createLinePlot(
    data: { x: number[]; y: number[]; name: string }[],
    title: string = 'Line Plot'
  ): void {
    const traces = data.map(d => ({
      x: d.x,
      y: d.y,
      type: 'scatter' as const,
      mode: 'lines' as const,
      name: d.name
    }))

    const layout = {
      title,
      xaxis: { title: 'X' },
      yaxis: { title: 'Y' }
    }

    Plotly.newPlot('plot', traces, layout)
  }

  static createHeatmap(
    data: number[][],
    title: string = 'Heatmap'
  ): void {
    const trace = {
      z: data,
      type: 'heatmap' as const
    }

    const layout = {
      title
    }

    Plotly.newPlot('plot', [trace], layout)
  }

  static createBoxPlot(
    data: { y: number[]; name: string }[],
    title: string = 'Box Plot'
  ): void {
    const traces = data.map(d => ({
      y: d.y,
      type: 'box' as const,
      name: d.name
    }))

    const layout = {
      title,
      yaxis: { title: 'Value' }
    }

    Plotly.newPlot('plot', traces, layout)
  }
}
```

## Machine Learning

### Linear Regression

```typescript
// src/data-science/linearRegression.ts
import { Matrix } from 'ml-matrix'
import * as ss from 'simple-statistics'

export class LinearRegression {
  private weights: number[] = []
  private bias: number = 0

  fit(X: Matrix, y: number[]): void {
    const rows = X.rows
    const cols = X.columns
    
    // Add bias term
    const XWithBias = new Matrix(rows, cols + 1)
    for (let i = 0; i < rows; i++) {
      XWithBias.set(i, 0, 1) // bias term
      for (let j = 0; j < cols; j++) {
        XWithBias.set(i, j + 1, X.get(i, j))
      }
    }
    
    // Calculate weights using normal equation
    const XT = XWithBias.transpose()
    const XTX = XT.mmul(XWithBias)
    const XTy = XT.mmul(new Matrix([y]).transpose())
    
    const XTXInv = XTX.inverse()
    const weights = XTXInv.mmul(XTy)
    
    this.bias = weights.get(0, 0)
    this.weights = []
    for (let i = 1; i < weights.rows; i++) {
      this.weights.push(weights.get(i, 0))
    }
  }

  predict(X: Matrix): number[] {
    const rows = X.rows
    const predictions: number[] = []
    
    for (let i = 0; i < rows; i++) {
      let prediction = this.bias
      for (let j = 0; j < this.weights.length; j++) {
        prediction += this.weights[j] * X.get(i, j)
      }
      predictions.push(prediction)
    }
    
    return predictions
  }

  score(X: Matrix, y: number[]): number {
    const predictions = this.predict(X)
    const yMean = ss.mean(y)
    
    let ssRes = 0
    let ssTot = 0
    
    for (let i = 0; i < y.length; i++) {
      ssRes += Math.pow(y[i] - predictions[i], 2)
      ssTot += Math.pow(y[i] - yMean, 2)
    }
    
    return 1 - (ssRes / ssTot)
  }
}
```

### K-Means Clustering

```typescript
// src/data-science/kMeans.ts
import { Matrix } from 'ml-matrix'
import { KMeans } from 'ml-kmeans'

export class KMeansClustering {
  private model: KMeans
  private centroids: Matrix | null = null
  private labels: number[] = []

  constructor(k: number, maxIterations: number = 100) {
    this.model = new KMeans({ k, maxIterations })
  }

  fit(X: Matrix): void {
    const result = this.model.fit(X)
    this.centroids = result.centroids
    this.labels = result.clusters
  }

  predict(X: Matrix): number[] {
    if (!this.centroids) {
      throw new Error('Model must be fitted before prediction')
    }

    const predictions: number[] = []
    const rows = X.rows
    const k = this.centroids.rows

    for (let i = 0; i < rows; i++) {
      let minDistance = Infinity
      let closestCluster = 0

      for (let j = 0; j < k; j++) {
        let distance = 0
        for (let l = 0; l < X.columns; l++) {
          distance += Math.pow(X.get(i, l) - this.centroids!.get(j, l), 2)
        }
        distance = Math.sqrt(distance)

        if (distance < minDistance) {
          minDistance = distance
          closestCluster = j
        }
      }

      predictions.push(closestCluster)
    }

    return predictions
  }

  getCentroids(): Matrix | null {
    return this.centroids
  }

  getLabels(): number[] {
    return this.labels
  }

  inertia(X: Matrix): number {
    if (!this.centroids) {
      throw new Error('Model must be fitted before calculating inertia')
    }

    let inertia = 0
    const rows = X.rows
    const k = this.centroids.rows

    for (let i = 0; i < rows; i++) {
      const cluster = this.labels[i]
      let distance = 0
      for (let j = 0; j < X.columns; j++) {
        distance += Math.pow(X.get(i, j) - this.centroids.get(cluster, j), 2)
      }
      inertia += distance
    }

    return inertia
  }
}
```

### Neural Network with TensorFlow.js

```typescript
// src/data-science/neuralNetwork.ts
import * as tf from '@tensorflow/tfjs-node'

export class NeuralNetwork {
  private model: tf.Sequential | null = null

  constructor(
    private inputShape: number,
    private hiddenLayers: number[],
    private outputUnits: number,
    private learningRate: number = 0.01
  ) {}

  buildModel(): void {
    this.model = tf.sequential()

    // Input layer
    this.model.add(tf.layers.dense({
      inputShape: [this.inputShape],
      units: this.hiddenLayers[0],
      activation: 'relu'
    }))

    // Hidden layers
    for (let i = 1; i < this.hiddenLayers.length; i++) {
      this.model.add(tf.layers.dense({
        units: this.hiddenLayers[i],
        activation: 'relu'
      }))
    }

    // Output layer
    this.model.add(tf.layers.dense({
      units: this.outputUnits,
      activation: this.outputUnits === 1 ? 'sigmoid' : 'softmax'
    }))

    // Compile model
    this.model.compile({
      optimizer: tf.train.adam(this.learningRate),
      loss: this.outputUnits === 1 ? 'binaryCrossentropy' : 'categoricalCrossentropy',
      metrics: ['accuracy']
    })
  }

  async train(
    X: tf.Tensor2D,
    y: tf.Tensor2D,
    epochs: number = 100,
    batchSize: number = 32,
    validationSplit: number = 0.2
  ): Promise<tf.History> {
    if (!this.model) {
      throw new Error('Model must be built before training')
    }

    const history = await this.model.fit(X, y, {
      epochs,
      batchSize,
      validationSplit,
      shuffle: true,
      verbose: 1
    })

    return history
  }

  async predict(X: tf.Tensor2D): Promise<tf.Tensor2D> {
    if (!this.model) {
      throw new Error('Model must be built before prediction')
    }

    return this.model.predict(X) as tf.Tensor2D
  }

  async evaluate(X: tf.Tensor2D, y: tf.Tensor2D): Promise<tf.Scalar[]> {
    if (!this.model) {
      throw new Error('Model must be built before evaluation')
    }

    return this.model.evaluate(X, y) as tf.Scalar[]
  }

  async save(path: string): Promise<void> {
    if (!this.model) {
      throw new Error('Model must be built before saving')
    }

    await this.model.save(`file://${path}`)
  }

  async load(path: string): Promise<void> {
    this.model = await tf.loadLayersModel(`file://${path}`)
  }
}
```

## Statistical Analysis

### Descriptive Statistics

```typescript
// src/data-science/statistics.ts
import * as ss from 'simple-statistics'

export class StatisticalAnalysis {
  static descriptiveStats(data: number[]): Record<string, number> {
    return {
      count: data.length,
      mean: ss.mean(data),
      median: ss.median(data),
      mode: ss.mode(data),
      standardDeviation: ss.standardDeviation(data),
      variance: ss.variance(data),
      min: ss.min(data),
      max: ss.max(data),
      range: ss.max(data) - ss.min(data),
      q1: ss.quantile(data, 0.25),
      q3: ss.quantile(data, 0.75),
      iqr: ss.quantile(data, 0.75) - ss.quantile(data, 0.25),
      skewness: ss.sampleSkewness(data),
      kurtosis: ss.sampleKurtosis(data)
    }
  }

  static correlation(x: number[], y: number[]): number {
    return ss.sampleCorrelation(x, y)
  }

  static linearRegression(x: number[], y: number[]): {
    slope: number
    intercept: number
    r2: number
  } {
    const regression = ss.linearRegression(x.map((xi, i) => [xi, y[i]]))
    const r2 = ss.rSquared(x.map((xi, i) => [xi, y[i]]), regression)
    
    return {
      slope: regression.m,
      intercept: regression.b,
      r2
    }
  }

  static tTest(sample1: number[], sample2: number[]): {
    statistic: number
    pValue: number
    significant: boolean
  } {
    const tStat = ss.tTest(sample1, sample2)
    const pValue = ss.tTest(sample1, sample2)
    const significant = pValue < 0.05
    
    return {
      statistic: tStat,
      pValue,
      significant
    }
  }

  static chiSquareTest(observed: number[][], expected?: number[][]): {
    statistic: number
    pValue: number
    significant: boolean
  } {
    // This is a simplified implementation
    // In practice, you'd use a proper chi-square test library
    const statistic = 0 // Calculate chi-square statistic
    const pValue = 0.05 // Calculate p-value
    const significant = pValue < 0.05
    
    return {
      statistic,
      pValue,
      significant
    }
  }
}
```

## Time Series Analysis

### Time Series Processing

```typescript
// src/data-science/timeSeries.ts
import * as ss from 'simple-statistics'

export interface TimeSeriesPoint {
  timestamp: Date
  value: number
}

export class TimeSeriesAnalysis {
  private data: TimeSeriesPoint[] = []

  constructor(data: TimeSeriesPoint[]) {
    this.data = data.sort((a, b) => a.timestamp.getTime() - b.timestamp.getTime())
  }

  getValues(): number[] {
    return this.data.map(point => point.value)
  }

  getTimestamps(): Date[] {
    return this.data.map(point => point.timestamp)
  }

  movingAverage(windowSize: number): number[] {
    const values = this.getValues()
    const result: number[] = []
    
    for (let i = windowSize - 1; i < values.length; i++) {
      const window = values.slice(i - windowSize + 1, i + 1)
      result.push(ss.mean(window))
    }
    
    return result
  }

  exponentialSmoothing(alpha: number): number[] {
    const values = this.getValues()
    const result: number[] = [values[0]]
    
    for (let i = 1; i < values.length; i++) {
      const smoothed = alpha * values[i] + (1 - alpha) * result[i - 1]
      result.push(smoothed)
    }
    
    return result
  }

  seasonalDecomposition(): {
    trend: number[]
    seasonal: number[]
    residual: number[]
  } {
    const values = this.getValues()
    const trend = this.movingAverage(12) // Assuming monthly data
    const seasonal: number[] = []
    const residual: number[] = []
    
    // Calculate seasonal component
    for (let i = 0; i < values.length; i++) {
      const trendValue = i < trend.length ? trend[i] : trend[trend.length - 1]
      seasonal.push(values[i] - trendValue)
    }
    
    // Calculate residual component
    for (let i = 0; i < values.length; i++) {
      const trendValue = i < trend.length ? trend[i] : trend[trend.length - 1]
      const seasonalValue = i < seasonal.length ? seasonal[i] : 0
      residual.push(values[i] - trendValue - seasonalValue)
    }
    
    return { trend, seasonal, residual }
  }

  detectAnomalies(threshold: number = 2): number[] {
    const values = this.getValues()
    const mean = ss.mean(values)
    const std = ss.standardDeviation(values)
    const anomalies: number[] = []
    
    for (let i = 0; i < values.length; i++) {
      const zScore = Math.abs((values[i] - mean) / std)
      if (zScore > threshold) {
        anomalies.push(i)
      }
    }
    
    return anomalies
  }

  forecast(steps: number, method: 'linear' | 'exponential' = 'linear'): number[] {
    const values = this.getValues()
    const forecast: number[] = []
    
    if (method === 'linear') {
      const regression = ss.linearRegression(
        values.map((_, i) => [i, values[i]])
      )
      
      for (let i = 0; i < steps; i++) {
        const x = values.length + i
        const y = regression.m * x + regression.b
        forecast.push(y)
      }
    } else if (method === 'exponential') {
      const alpha = 0.3
      const smoothed = this.exponentialSmoothing(alpha)
      const lastValue = smoothed[smoothed.length - 1]
      
      for (let i = 0; i < steps; i++) {
        forecast.push(lastValue)
      }
    }
    
    return forecast
  }
}
```

## Best Practices

### Performance Optimization

```typescript
// src/data-science/performance.ts
export class PerformanceOptimizer {
  static async processLargeDataset<T>(
    data: T[],
    batchSize: number,
    processor: (batch: T[]) => Promise<void>
  ): Promise<void> {
    for (let i = 0; i < data.length; i += batchSize) {
      const batch = data.slice(i, i + batchSize)
      await processor(batch)
      
      // Allow other operations to run
      await new Promise(resolve => setImmediate(resolve))
    }
  }

  static createWorkerPool<T, R>(
    workerCount: number,
    workerFunction: (data: T) => R
  ): (data: T[]) => Promise<R[]> {
    return async (data: T[]): Promise<R[]> => {
      const results: R[] = []
      const chunkSize = Math.ceil(data.length / workerCount)
      
      const promises = Array.from({ length: workerCount }, (_, i) => {
        const start = i * chunkSize
        const end = Math.min(start + chunkSize, data.length)
        const chunk = data.slice(start, end)
        
        return Promise.all(chunk.map(workerFunction))
      })
      
      const chunkResults = await Promise.all(promises)
      return chunkResults.flat()
    }
  }
}
```

### Memory Management

```typescript
// src/data-science/memory.ts
export class MemoryManager {
  private static tensors: tf.Tensor[] = []

  static trackTensor(tensor: tf.Tensor): tf.Tensor {
    this.tensors.push(tensor)
    return tensor
  }

  static disposeAll(): void {
    this.tensors.forEach(tensor => tensor.dispose())
    this.tensors = []
  }

  static async processWithCleanup<T>(
    operation: () => Promise<T>
  ): Promise<T> {
    try {
      const result = await operation()
      return result
    } finally {
      this.disposeAll()
    }
  }
}
```

## Exercises

1. **Build a Data Pipeline**: Create a complete data processing pipeline with loading, cleaning, and transformation.

2. **Implement Machine Learning Models**: Build and compare different ML models for classification and regression.

3. **Create a Data Visualization Dashboard**: Build an interactive dashboard for data exploration and analysis.

4. **Develop a Time Series Forecasting System**: Implement time series analysis and forecasting capabilities.

5. **Build a Recommendation System**: Create a collaborative filtering recommendation system.

## Resources

- [TensorFlow.js Documentation](https://www.tensorflow.org/js)
- [ML-Matrix Documentation](https://mljs.github.io/matrix/)
- [Simple Statistics Documentation](https://simplestatistics.org/)
- [D3.js Documentation](https://d3js.org/)
- [Plotly.js Documentation](https://plotly.com/javascript/)


---

## 🎓 Lesson

For a detailed, graduate-level lesson on the Untapped Potential of TypeScript in Data Science, please see the [**The Untapped Potential of TypeScript in Data Science Lesson**](./LESSON.md).
