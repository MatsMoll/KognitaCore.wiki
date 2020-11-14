# TaskAnswer

This is a model that works as a superclass to all submitted answers
This is also the type that sould be be referenced to in the database

``` swift
public final class TaskAnswer: KognitaPersistenceModel
```

## Inheritance

[`KognitaPersistenceModel`](./KognitaPersistenceModel)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `tableName`

``` swift
var tableName: String = "TaskAnswer"
```

### `createdAt`

``` swift
var createdAt: Date?
```

### `updatedAt`

``` swift
var updatedAt: Date?
```

### `id`

``` swift
var id: Int?
```
