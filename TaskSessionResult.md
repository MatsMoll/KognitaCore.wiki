# TaskSessionResult

A protocol for a task tha can be practiced on

``` swift
public final class TaskSessionResult<T: Content>: Content, TaskSubmitResultable 
```

## Inheritance

`Content`, [`TaskSubmitResultable`](./TaskSubmitResultable)

## Properties

### `score`

``` swift
public let score: Double
```

### `progress`

``` swift
public var progress: Double
```

### `result`

``` swift
public let result: T
```
