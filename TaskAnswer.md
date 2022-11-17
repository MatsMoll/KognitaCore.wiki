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
public static var tableName: String = "TaskAnswer"
```

### `createdAt`

``` swift
@Timestamp(key: "createdAt", on: .create)
    public var createdAt: Date?
```

### `updatedAt`

``` swift
@Timestamp(key: "updatedAt", on: .update)
    public var updatedAt: Date?
```

### `id`

``` swift
@DBID(custom: "id")
    public var id: Int?
```
