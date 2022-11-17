# TaskBetaFormat

``` swift
public struct TaskBetaFormat: Content 
```

## Inheritance

`Content`

## Properties

### `description`

Some html that contains extra information about the task if needed

``` swift
public var description: String?
```

### `question`

The question needed to answer the task

``` swift
public var question: String
```

### `solution`

A soulution to the task (May be changed to support multiple solutions)

``` swift
public var solution: String?
```

### `examPaperSemester`

The semester of the exam

``` swift
public var examPaperSemester: TaskExamSemester?
```

### `examPaperYear`

The year of the exam

``` swift
public var examPaperYear: Int?
```

### `editedTaskID`

The id of the new edited task if there exists one

``` swift
public var editedTaskID: Task.ID?
```
