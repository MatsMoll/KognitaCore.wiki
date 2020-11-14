# KognitaPersistenceModel

A protocol that defines a Model to be used in Kognita

``` swift
public protocol KognitaPersistenceModel: Model
```

## Inheritance

`Model`

## Requirements

### tableName

``` swift
var tableName: String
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
