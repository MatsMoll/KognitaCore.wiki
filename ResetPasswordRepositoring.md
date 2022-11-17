# ResetPasswordRepositoring

``` swift
public protocol ResetPasswordRepositoring 
```

## Requirements

### startReset(for:​)

``` swift
func startReset(for user: User) throws -> EventLoopFuture<User.ResetPassword.Token.Create.Response>
```

### reset(to:​with:​)

``` swift
func reset(to content: User.ResetPassword.Data, with token: String) throws -> EventLoopFuture<Void>
```
