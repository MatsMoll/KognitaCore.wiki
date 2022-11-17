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
public static var tableName: String = "User.ResetPassword.Token"
```

### `id`

``` swift
@DBID(custom: "id")
        public var id: Int?
```

### `deletedAt`

The date the token expires

``` swift
@Timestamp(key: "deletedAt", on: .delete)
        public var deletedAt: Date?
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
