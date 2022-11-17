# TestSessionRepresentable

``` swift
public protocol TestSessionRepresentable 
```

## Default Implementations

### `hasSubmitted`

``` swift
public var hasSubmitted: Bool 
```

## Requirements

### userID

``` swift
var userID: User.ID 
```

### testID

``` swift
var testID: SubjectTest.ID 
```

### submittedAt

``` swift
var submittedAt: Date? 
```

### executedAt

``` swift
var executedAt: Date? 
```

### hasSubmitted

``` swift
var hasSubmitted: Bool 
```

### requireID()

``` swift
func requireID() throws -> Int
```

### submit(on:​)

``` swift
func submit(on database: Database) throws -> EventLoopFuture<TestSessionRepresentable>
```
