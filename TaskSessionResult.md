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
let score: Double
```

### `progress`

``` swift
var progress: Double
```

### `result`

``` swift
let result: T
```
