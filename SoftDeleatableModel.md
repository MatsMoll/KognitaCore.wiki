# SoftDeleatableModel

``` swift
public protocol SoftDeleatableModel: KognitaPersistenceModel 
```

## Inheritance

[`KognitaPersistenceModel`](./KognitaPersistenceModel)

## Default Implementations

### `deletedAtKey`

``` swift
public static var deletedAtKey: WritableKeyPath<Self, Date?>? 
```

## Requirements

### deletedAt

The date a modal was deleted at

``` swift
var deletedAt: Date? 
```
