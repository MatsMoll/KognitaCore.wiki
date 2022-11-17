# MultipleChoiceTask.DatabaseRepository

A database implementation of a `MultipleChoiceTaskRepository`

``` swift
public struct DatabaseRepository: MultipleChoiseTaskRepository, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`MultipleChoiseTaskRepository`](./MultipleChoiseTaskRepository)

## Properties

### `database`

The database to connect to

``` swift
public let database: Database
```

## Methods

### `multipleChoiseAnswers(in:taskID:)`

``` swift
public func multipleChoiseAnswers(in sessionID: Sessions.ID, taskID: Task.ID) -> EventLoopFuture<[MultipleChoiceTaskChoice.Answered]> 
```

### `task(withID:)`

``` swift
public func task(withID taskID: Task.ID) throws -> EventLoopFuture<MultipleChoiceTask> 
```

### `create(from:by:)`

``` swift
public func create(from content: MultipleChoiceTask.Create.Data, by user: User?) throws -> EventLoopFuture<MultipleChoiceTask> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: MultipleChoiceTask.Update.Data, by user: User) throws -> EventLoopFuture<MultipleChoiceTask> 
```

### `deleteModelWith(id:by:)`

``` swift
public func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void> 
```

### `importTask(from:in:examID:resourceMap:)`

``` swift
public func importTask(from taskContent: MultipleChoiceTask.Import, in subtopic: Subtopic, examID: Exam.ID?, resourceMap: [Resource.ID: Resource.ID]) throws -> EventLoopFuture<Void> 
```

### `get(task:)`

``` swift
public func get(task: MultipleChoiceTask) throws -> EventLoopFuture<MultipleChoiceTask> 
```

### `content(for:)`

``` swift
public func content(for multiple: MultipleChoiceTask) throws -> EventLoopFuture<(TaskPreviewContent, MultipleChoiceTask)> 
```

### `evaluate(_:for:)`

Evaluates the submited data and returns a score indicating *how much correct* the answer was

``` swift
public func evaluate(_ choises: [MultipleChoiceTaskChoice.ID], for taskID: MultipleChoiceTask.ID) throws -> EventLoopFuture<TaskSessionResult<[MultipleChoiceTaskChoice.Result]>> 
```

### `evaluate(_:agenst:)`

Evaluates the submited data and returns a score indicating *how much correct* the answer was

``` swift
public func evaluate(_ choises: [MultipleChoiceTaskChoice.ID], agenst correctChoises: [MultipleChoiceTaskChoice]) throws -> TaskSessionResult<[MultipleChoiceTaskChoice.Result]> 
```

### `create(answer:sessionID:)`

``` swift
public func create(answer submit: MultipleChoiceTask.Submit, sessionID: TestSession.ID) -> EventLoopFuture<[TaskAnswer]> 
```

### `createAnswer(choiseID:sessionID:)`

``` swift
public func createAnswer(choiseID: MultipleChoiceTaskChoice.ID, sessionID: TestSession.ID) -> EventLoopFuture<TaskAnswer> 
```

### `correctChoisesFor(taskID:)`

``` swift
public func correctChoisesFor(taskID: Task.ID) -> EventLoopFuture<[MultipleChoiceTaskChoice]> 
```

### `modifyContent(forID:)`

``` swift
public func modifyContent(forID taskID: Task.ID) throws -> EventLoopFuture<MultipleChoiceTask.ModifyContent> 
```

### `choisesFor(taskID:)`

``` swift
public func choisesFor(taskID: MultipleChoiceTask.ID) -> EventLoopFuture<[MultipleChoiceTaskChoice]> 
```

### `forceDelete(taskID:by:)`

``` swift
public func forceDelete(taskID: Task.ID, by user: User) -> EventLoopFuture<Void> 
```
