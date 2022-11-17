# PracticeSessionRepresentable

``` swift
public protocol PracticeSessionRepresentable: Codable 
```

## Inheritance

`Codable`

## Requirements

### id

``` swift
var id: Int? 
```

### userID

``` swift
var userID: User.ID 
```

### createdAt

``` swift
var createdAt: Date? 
```

### endedAt

``` swift
var endedAt: Date? 
```

### numberOfTaskGoal

``` swift
var numberOfTaskGoal: Int 
```

### requireID()

``` swift
func requireID() throws -> Int
```

### content()

``` swift
func content() -> PracticeSession
```

### end(on:​)

``` swift
func end(on database: Database) -> EventLoopFuture<PracticeSessionRepresentable>
```

### extendSession(with:​on:​)

``` swift
func extendSession(with numberOfTasks: Int, on database: Database) -> EventLoopFuture<PracticeSessionRepresentable>
```
