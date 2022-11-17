# VerifyEmailSendable

``` swift
public protocol VerifyEmailSendable 
```

## Requirements

### sendEmail(with:​)

``` swift
func sendEmail(with token: User.VerifyEmail.EmailContent) throws -> EventLoopFuture<Void>
```
