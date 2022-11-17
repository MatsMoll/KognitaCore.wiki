# KognitaModelUpdatable

``` swift
public protocol KognitaModelUpdatable: KognitaCRUDModel 
```

## Inheritance

[`KognitaCRUDModel`](./KognitaCRUDModel)

## Requirements

### EditData

``` swift
associatedtype EditData
```

### updateValues(with:​)

``` swift
func updateValues(with content: EditData) throws
```
