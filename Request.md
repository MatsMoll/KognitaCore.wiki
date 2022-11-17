# Extensions on Request

## Properties

### `metrics`

``` swift
public var metrics: MetricsFactory 
```

## Methods

### `repositories(file:function:transaction:)`

``` swift
public func repositories<T>(file: String = #file, function: String = #function, transaction: @escaping (RepositoriesRepresentable) -> EventLoopFuture<T>) -> EventLoopFuture<T> 
```

### `repositories(file:function:transaction:)`

``` swift
public func repositories<T>(file: String = #file, function: String = #function, transaction: @escaping (RepositoriesRepresentable) throws -> EventLoopFuture<T>) -> EventLoopFuture<T> 
```
