# SessionUserAuthenticator

``` swift
public struct SessionUserAuthenticator: SessionAuthenticator 
```

## Inheritance

`SessionAuthenticator`

## Nested Type Aliases

### `User`

``` swift
public typealias User = KognitaModels.User
```

## Methods

### `authenticate(sessionID:for:)`

``` swift
public func authenticate(sessionID: User.ID, for request: Request) -> EventLoopFuture<Void> 
```
