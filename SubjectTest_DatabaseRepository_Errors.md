# SubjectTest.DatabaseRepository.Errors

``` swift
public enum Errors: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `testIsClosed`

``` swift
case testIsClosed
```

### `alreadyEntered`

``` swift
case alreadyEntered(sessionID: TestSession.ID)
```

### `incorrectPassword`

``` swift
case incorrectPassword
```

### `testHasNotBeenHeldYet`

``` swift
case testHasNotBeenHeldYet
```

### `alreadyEnded`

``` swift
case alreadyEnded
```
