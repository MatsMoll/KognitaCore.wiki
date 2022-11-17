# Extensions on EventLoopFuture

## Methods

### `failableFlatMap(event:)`

``` swift
public func failableFlatMap<Result>(event: @escaping (Value) throws -> EventLoopFuture<Result>) -> EventLoopFuture<Result> 
```

### `ifFalse(throw:)`

``` swift
public func ifFalse(throw error: Error) -> EventLoopFuture<Void> 
```

### `ifTrue(throw:)`

``` swift
public func ifTrue(throw error: Error) -> EventLoopFuture<Void> 
```
