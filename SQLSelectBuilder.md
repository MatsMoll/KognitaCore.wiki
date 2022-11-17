# Extensions on SQLSelectBuilder

## Methods

### `all(decoding:_:)`

``` swift
public func all<A, B>(decoding: A.Type, _ bType: B.Type) -> EventLoopFuture<[(A, B)]>
        where A: Decodable, B: Decodable 
```
