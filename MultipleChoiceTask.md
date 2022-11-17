# Extensions on MultipleChoiceTask

## Methods

### `create(creator:subtopic:task:isMultipleSelect:choises:isTestable:exam:on:)`

``` swift
public static func create(
        creator: User?       = nil,
        subtopic: Subtopic?   = nil,
        task: TaskDatabaseModel?       = nil,
        isMultipleSelect: Bool        = true,
        choises: [MultipleChoiceTaskChoice.Create.Data] = MultipleChoiceTaskChoice.Create.Data.standard,
        isTestable: Bool        = false,
        exam: Exam? = nil,
        on app: Application
    ) throws -> MultipleChoiceTask 
```

### `create(taskId:isMultipleSelect:choises:on:)`

``` swift
public static func create(
        taskId: Task.ID,
        isMultipleSelect: Bool        = true,
        choises: [MultipleChoiceTaskChoice.Create.Data] = MultipleChoiceTaskChoice.Create.Data.standard,
        on app: Application
    ) throws -> MultipleChoiceTask 
```
