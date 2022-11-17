# PracticeSession.PracticeParameter

``` swift
public struct PracticeParameter: Content, PracticeSessionRepresentable 
```

## Inheritance

`Content`, [`PracticeSessionRepresentable`](./PracticeSessionRepresentable)

## Nested Type Aliases

### `ParameterModel`

``` swift
public typealias ParameterModel = PracticeParameter
```

### `ResolvedParameter`

``` swift
public typealias ResolvedParameter = EventLoopFuture<PracticeParameter>
```

## Properties

### `id`

``` swift
public var id: Int? 
```

### `userID`

``` swift
public var userID: User.ID 
```

### `createdAt`

``` swift
public var createdAt: Date? 
```

### `endedAt`

``` swift
public var endedAt: Date? 
```

### `numberOfTaskGoal`

``` swift
public var numberOfTaskGoal: Int 
```

## Methods

### `requireID()`

``` swift
public func requireID() throws -> Int 
```

### `content()`

``` swift
public func content() -> PracticeSession 
```

### `resolveWith(_:database:)`

``` swift
public static func resolveWith(_ id: Int, database: Database) -> EventLoopFuture<PracticeSessionRepresentable> 
```

### `end(on:)`

``` swift
public func end(on database: Database) -> EventLoopFuture<PracticeSessionRepresentable> 
```

### `extendSession(with:on:)`

``` swift
public func extendSession(with numberOfTasks: Int, on database: Database) -> EventLoopFuture<PracticeSessionRepresentable> 
```
