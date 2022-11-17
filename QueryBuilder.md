# Extensions on QueryBuilder

## Methods

### `all(_:)`

``` swift
public func all<Joined>(
        _ joined: Joined.Type
    ) -> EventLoopFuture<[Joined]>
        where
            Joined: Schema 
```

### `all(_:_:)`

``` swift
public func all<Joined, JoinedTwo>(
        _ joined: Joined.Type,
        _ joinedTwo: JoinedTwo.Type
    ) -> EventLoopFuture<[(Joined, JoinedTwo)]>
        where Joined: Schema, JoinedTwo: Schema 
```

### `all(_:_:_:)`

``` swift
public func all<Joined, JoinedTwo, JoinedThree>(
        _ joined: Joined.Type,
        _ joinedTwo: JoinedTwo.Type,
        _ joinedThree: JoinedThree.Type
    ) -> EventLoopFuture<[(Joined, JoinedTwo, JoinedThree)]>
        where Joined: Schema, JoinedTwo: Schema, JoinedThree: Schema 
```

### `all(_:_:_:)`

``` swift
public func all<Joined, JoinedTwo, JoinedThree>(
        _ joined: Joined.Type,
        _ joinedTwo: JoinedTwo.Type,
        _ joinedThree: Optional<JoinedThree>.Type
    ) -> EventLoopFuture<[(Joined, JoinedTwo, JoinedThree?)]>
        where Joined: Schema, JoinedTwo: Schema, JoinedThree: Schema 
```

### `all(_:_:_:_:)`

``` swift
public func all<Joined, JoinedTwo, JoinedThree, Four>(
        _ joined: Joined.Type,
        _ joinedTwo: JoinedTwo.Type,
        _ joinedThree: JoinedThree.Type,
        _ four: Optional<Four>.Type
    ) -> EventLoopFuture<[(Joined, JoinedTwo, JoinedThree, Four?)]>
        where Joined: Schema, JoinedTwo: Schema, JoinedThree: Schema, Four: Schema 
```

### `all(_:_:)`

``` swift
public func all<Joined, JoinedTwo>(
        _ joined: Joined.Type,
        _ joinedTwo: Optional<JoinedTwo>.Type
    ) -> EventLoopFuture<[(Joined, JoinedTwo?)]>
        where Joined: Schema, JoinedTwo: Schema 
```

### `all(_:_:_:)`

``` swift
public func all<Joined, JoinedTwo, JoinedThird>(
        _ joined: Joined.Type,
        _ joinedTwo: Optional<JoinedTwo>.Type,
        _ joinedThired: Optional<JoinedThird>.Type
    ) -> EventLoopFuture<[(Joined, JoinedTwo?, JoinedThird?)]>
    where Joined: Schema, JoinedTwo: Schema, JoinedThird: Schema 
```

### `first(_:)`

``` swift
public func first<Joined>(
        _ joined: Joined.Type
    ) -> EventLoopFuture<Joined?>
        where
            Joined: Schema 
```

### `first(_:_:)`

``` swift
public func first<Joined, JoinedTwo>(
        _ joined: Joined.Type, _ joinedTwo: JoinedTwo.Type
    ) -> EventLoopFuture<(Joined, JoinedTwo)?>
        where
        Joined: Schema,
        JoinedTwo: Schema 
```

### `first(_:_:_:)`

``` swift
public func first<Joined, JoinedTwo, JoinedThree>(
        _ joined: Joined.Type, _ joinedTwo: JoinedTwo.Type, _ joinedThree: JoinedThree.Type
    ) -> EventLoopFuture<(Joined, JoinedTwo, JoinedThree)?>
        where
        Joined: Schema,
        JoinedTwo: Schema,
        JoinedThree: Schema 
```

### `first(_:_:)`

``` swift
public func first<Joined, JoinedTwo>(
        _ joined: Joined.Type, _ joinedTwo: Optional<JoinedTwo>.Type
    ) -> EventLoopFuture<(Joined, JoinedTwo?)?>
        where
        Joined: Schema,
        JoinedTwo: Schema 
```

### `first(_:_:_:)`

``` swift
public func first<Joined, JoinedTwo, JoinedThird>(
        _ joined: Joined.Type, _ joinedTwo: Optional<JoinedTwo>.Type, _ joinedThird: Optional<JoinedThird>.Type
    ) -> EventLoopFuture<(Joined, JoinedTwo?, JoinedThird?)?>
        where
        Joined: Schema,
        JoinedTwo: Schema,
        JoinedThird: Schema 
```

### `all(with:)`

``` swift
public func all<T: FluentKit.Model>(with joined: KeyPath<Model, ParentProperty<Model, T>>) -> EventLoopFuture<[Model]> 
```

### `all(with:_:)`

``` swift
public func all<A: FluentKit.Model, B: FluentKit.Model>(with joined: KeyPath<Model, ParentProperty<Model, A>>, _ joinedTwo: KeyPath<Model, OptionalParentProperty<Model, B>>) -> EventLoopFuture<[Model]> 
```

### `all(with:_:)`

``` swift
public func all<A: FluentKit.Model, B: FluentKit.Model>(with joined: KeyPath<Model, ParentProperty<Model, A>>, _ joinedTwo: KeyPath<Model, ParentProperty<Model, B>>) -> EventLoopFuture<[Model]> 
```

### `all(with:_:)`

``` swift
public func all<A: FluentKit.Model, B: FluentKit.Model>(with joined: KeyPath<Model, ParentProperty<Model, A>>, _ joinedTwo: KeyPath<A, ParentProperty<A, B>>) -> EventLoopFuture<[Model]> 
```

### `all(with:_:_:)`

``` swift
public func all<A: FluentKit.Model, B: FluentKit.Model, C: FluentKit.Model>(with joined: KeyPath<Model, ParentProperty<Model, A>>, _ joinedTwo: KeyPath<Model, ParentProperty<Model, B>>, _ joinedThree: KeyPath<B, ParentProperty<B, C>>) -> EventLoopFuture<[Model]> 
```

### `all(with:_:_:)`

``` swift
public func all<A: FluentKit.Model, B: FluentKit.Model, C: FluentKit.Model>(with joined: KeyPath<Model, ParentProperty<Model, A>>, _ joinedTwo: KeyPath<Model, ParentProperty<Model, B>>, _ joinedThree: KeyPath<Model, ParentProperty<Model, C>>) -> EventLoopFuture<[Model]> 
```
