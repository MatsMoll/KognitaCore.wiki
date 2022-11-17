# TaskResultContent

``` swift
public struct TaskResultContent: Content 
```

## Inheritance

`Content`

## Properties

### `result`

``` swift
public let result: TaskResult
```

### `daysUntilRevisit`

``` swift
public let daysUntilRevisit: Int?
```

### `description`

``` swift
public var description: String 
```

### `revisitColorClass`

The bootstrap color class to use based on the `daysUntilRevisit` variable

``` swift
public var revisitColorClass: String 
```

### `sessionId`

``` swift
public var sessionId: PracticeSession.ID? 
```
