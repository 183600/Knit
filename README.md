# structured-concurrency

A comprehensive structured concurrency library for Haskell, inspired by
Trio (Python), Kotlin Coroutines, and Java's Project Loom.

## Why?

Haskell's `async` library provides powerful primitives, but lacks:

- **Lexical scoping** of concurrent lifetimes
- **Automatic cancellation propagation** when a scope exits
- **Structured error handling** across task trees
- **Backpressure-aware** task spawning
- **Observability** (task trees, deadlock detection)

`structured-concurrency` ensures that **no thread outlives its scope**,
**errors always propagate**, and **resources are always cleaned up**.

## Quick Start

```haskell
import Control.Concurrent.Structured

main :: IO ()
main = do
  results <- withScope $ \scope -> do
    -- Spawn child tasks bound to this scope
    task1 <- spawn scope $ do
      threadDelay 1_000_000
      pure 42

    task2 <- spawn scope $ do
      threadDelay 500_000
      pure 17

    -- Wait for specific results
    r1 <- await task1
    r2 <- await task2
    pure (r1 + r2)

  print results -- 59
```

## Features

### Scoped Task Lifetimes

```haskell
-- All tasks are guaranteed to finish before withScope returns
withScope $ \scope -> do
  spawn_ scope worker1
  spawn_ scope worker2
  -- On scope exit: waits for all children
  -- On exception: cancels all children, then re-throws
```

### Nested Scopes

```haskell
withScope $ \outer -> do
  spawn_ outer $ withScope $ \inner -> do
    spawn_ inner subtask1
    spawn_ inner subtask2
  spawn_ outer mainTask
```

### Cancellation

```haskell
withScope $ \scope -> do
  task <- spawn scope longRunningWork
  cancel task  -- cooperative cancellation via async exception

  -- Or cancel entire scope:
  cancelScope scope
```

### Race & Concurrently

```haskell
-- Return first result, cancel the rest
winner <- race scope [httpGet url1, httpGet url2, httpGet url3]

-- Run all, collect all results
results <- concurrently scope [fetchA, fetchB, fetchC]
```

### Supervised Scopes

```haskell
-- If any child fails, cancel all siblings and propagate
withSupervisedScope $ \scope -> do
  spawn_ scope criticalWorker1
  spawn_ scope criticalWorker2
  -- If either throws, the other is cancelled

-- Custom supervision strategies
withScope' (SupervisionPolicy OneForAll MaxRestarts{count=3, window=60}) $
  \scope -> do
    spawn_ scope worker1
    spawn_ scope worker2
```

### Task Groups with Backpressure

```haskell
-- At most 10 concurrent tasks
withTaskGroup scope (maxConcurrency 10) $ \group -> do
  forM_ urls $ \url -> do
    submitTask group (fetch url)
  collectAll group
```

### Timeouts

```haskell
result <- withTimeout scope (seconds 30) $ do
  longComputation
-- result :: Maybe a
```

### Observability

```haskell
withScope $ \scope -> do
  spawn_ scope (labeled "http-worker" httpWork)
  spawn_ scope (labeled "db-writer" dbWork)

  tree <- inspectScope scope
  -- ScopeTree
  --   ├── "http-worker" (Running, 2.3s)
  --   └── "db-writer"   (Running, 1.1s)
```

## Comparison

| Feature | async | ki | structured-concurrency |
|---------|-------|----|----------------------|
| Scoped lifetimes | ❌ | ✅ | ✅ |
| Nested scopes | ❌ | ⚠️ | ✅ |
| Supervision policies | ❌ | ❌ | ✅ |
| Task groups / backpressure | ❌ | ❌ | ✅ |
| Cancellation propagation | ⚠️ | ✅ | ✅ |
| Observability / introspection | ❌ | ❌ | ✅ |
| Timeout integration | ❌ | ❌ | ✅ |

## Installation

```
cabal install structured-concurrency
```

```cabal
build-depends: structured-concurrency >= 0.1
```
