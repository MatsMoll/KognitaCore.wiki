# TaskResultContent

``` swift
public struct TaskResultContent: Content
```

## Inheritance

`Content`

## Properties

### `result`

``` swift
let result: TaskResult
```

### `daysUntilRevisit`

``` swift
let daysUntilRevisit: Int?
```

### `description`

``` swift
var description: String
```

### `revisitColorClass`

The bootstrap color class to use based on the `daysUntilRevisit` variable

``` swift
var revisitColorClass: String
```

### `sessionId`

``` swift
var sessionId: PracticeSession.ID?
```
