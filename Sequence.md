# Extensions on Sequence

## Methods

### `group(by:)`

``` swift
public func group<P>(by path: KeyPath<Element, P>) -> [P: [Element]] where P: Hashable 
```

### `count(equal:)`

``` swift
public func count<T>(equal path: KeyPath<Element, T>) -> [T: Int] where T: Hashable 
```
