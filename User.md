# Extensions on User

## Properties

### `sessionID`

``` swift
public var sessionID: User.ID 
```

## Methods

### `basicAuthMiddleware()`

``` swift
public static func basicAuthMiddleware() -> BasicUserAuthenticator 
```

### `sessionAuthMiddleware()`

``` swift
public static func sessionAuthMiddleware() -> SessionUserAuthenticator 
```

### `bearerAuthMiddleware()`

``` swift
public static func bearerAuthMiddleware() -> BearerUserAuthenticator 
```

### `create(username:email:isAdmin:pictureUrl:isEmailVerified:on:)`

``` swift
public static func create(username: String? = nil, email: String? = nil, isAdmin: Bool = true, pictureUrl: String? = nil, isEmailVerified: Bool = true, on app: Application) throws -> User 
```
