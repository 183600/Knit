# structured-concurrency — Implementation Plan

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│              Public API Layer               │
│  withScope, spawn, await, race, cancel ...  │
├─────────────────────────────────────────────┤
│            Supervision Layer                │
│  OneForOne, OneForAll, RestForOne policies   │
├─────────────────────────────────────────────┤
│            Scope Management                 │
│  ScopeState, child tracking, cancellation   │
├─────────────────────────────────────────────┤
│            Task Abstraction                 │
│  Task, TaskGroup, lifecycle management      │
├─────────────────────────────────────────────┤
│           Cancellation Engine               │
│  Cooperative cancellation, exception masks  │
├─────────────────────────────────────────────┤
│         GHC RTS Integration                 │
│  forkIO, throwTo, MVar, STM, IORef          │
└─────────────────────────────────────────────┘
```

## Module Structure

```
src/
  Control/
    Concurrent/
      Structured.hs                  -- Re-export public API
      Structured/
        Types.hs                     -- Core types
        Scope.hs                     -- Scope implementation
        Task.hs                      -- Task implementation
        Cancellation.hs              -- Cancellation engine
        Supervision.hs               -- Supervision policies
        TaskGroup.hs                 -- Bounded task groups
        Combinators.hs               -- race, concurrently, etc.
        Timeout.hs                   -- Timeout integration
        Observability.hs             -- Introspection / task trees
        Exception.hs                 -- Exception hierarchy
```
