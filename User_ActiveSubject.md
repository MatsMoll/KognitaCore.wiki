# User.ActiveSubject

``` swift
public final class ActiveSubject: KognitaPersistenceModel 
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
public static var tableName: String = "User.ActiveSubject"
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

### `subjectID`

``` swift
public var subjectID: Subject.ID 
```

### `canPractice`

``` swift
@Field(key: "canPractice")
        public var canPractice: Bool
```
