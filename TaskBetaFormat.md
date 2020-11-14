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
var description: String?
```

### `question`

The question needed to answer the task

``` swift
var question: String
```

### `solution`

A soulution to the task (May be changed to support multiple solutions)

``` swift
var solution: String?
```

### `examPaperSemester`

The semester of the exam

``` swift
var examPaperSemester: TaskExamSemester?
```

### `examPaperYear`

The year of the exam

``` swift
var examPaperYear: Int?
```

### `editedTaskID`

The id of the new edited task if there exists one

``` swift
var editedTaskID: Task.ID?
```
