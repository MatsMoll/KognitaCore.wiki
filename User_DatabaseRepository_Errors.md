# User.DatabaseRepository.Errors

``` swift
public enum Errors
```

## Inheritance

`LocalizedError`

## Enumeration Cases

### `passwordMismatch`

``` swift
case passwordMismatch
```

### `missingInput`

``` swift
case missingInput
```

### `misformed`

``` swift
case misformed(field: String, reason: String)
```

### `unauthorized`

``` swift
case unauthorized
```

### `existingUser`

``` swift
case existingUser(email: String)
```

### `existingUsername`

``` swift
case existingUsername(username: String)
```

### `invalidRecruterToken`

``` swift
case invalidRecruterToken
```

### `invalidEmail`

``` swift
case invalidEmail
```

## Properties

### `errorDescription`

``` swift
var errorDescription: String?
```
