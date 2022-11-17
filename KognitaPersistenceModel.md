# KognitaPersistenceModel

A protocol that defines a Model to be used in Kognita

``` swift
public protocol KognitaPersistenceModel: Model 
```

## Inheritance

`Model`

## Default Implementations

### `schema`

``` swift
public static var schema: String 
```

## Requirements

### tableName

``` swift
static var tableName: String 
```

### createdAt

Creation at data

``` swift
var createdAt: Date? 
```

### updatedAt

Updated at data

``` swift
var updatedAt: Date? 
```
