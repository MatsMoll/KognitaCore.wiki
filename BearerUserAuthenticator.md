# BearerUserAuthenticator

``` swift
public struct BearerUserAuthenticator: BearerAuthenticator 
```

## Inheritance

`BearerAuthenticator`

## Methods

### `authenticate(bearer:for:)`

``` swift
public func authenticate(bearer: BearerAuthorization, for request: Request) -> EventLoopFuture<Void> 
```
