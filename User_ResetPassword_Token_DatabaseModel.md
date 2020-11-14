# User.ResetPassword.Token.DatabaseModel

``` swift
public final class DatabaseModel: KognitaPersistenceModel, SoftDeleatableModel
```

## Inheritance

[`KognitaPersistenceModel`](./KognitaPersistenceModel), [`SoftDeleatableModel`](./SoftDeleatableModel)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `tableName`

``` swift
var tableName: String = "User.ResetPassword.Token"
```

### `id`

``` swift
var id: Int?
```

### `deletedAt`

The date the token expires

``` swift
var deletedAt: Date?
```

### `createdAt`

``` swift
var createdAt: Date?
```

### `updatedAt`

``` swift
var updatedAt: Date?
```
