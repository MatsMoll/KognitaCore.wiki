# TypingTask.DatabaseRepository

A database implementation of a `TypingTaskRepository`

``` swift
public struct DatabaseRepository: TypingTaskRepository, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`TypingTaskRepository`](./TypingTaskRepository)

## Properties

### `database`

The database the repo is connected to

``` swift
public let database: Database
```

## Methods

### `typingTaskAnswer(in:taskID:)`

``` swift
public func typingTaskAnswer(in sessionID: Sessions.ID, taskID: Task.ID) -> EventLoopFuture<TypingTask.Answer?> 
```

### `create(from:by:)`

``` swift
public func create(from content: TypingTask.Create.Data, by user: User?) throws -> EventLoopFuture<TypingTask> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: TypingTask.Create.Data, by user: User) throws -> EventLoopFuture<TypingTask.Update.Response> 
```

### `deleteModelWith(id:by:)`

``` swift
public func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void> 
```

### `importTask(from:in:examID:resourceMap:)`

``` swift
public func importTask(from task: TypingTask.Import, in subtopic: Subtopic, examID: Exam.ID?, resourceMap: [Resource.ID: Resource.ID]) -> EventLoopFuture<Void> 
```

### `content(for:)`

``` swift
public func content(for flashCard: TypingTask) -> EventLoopFuture<TaskPreviewContent> 
```

### `createAnswer(for:withTextSubmittion:)`

``` swift
public func createAnswer(for taskID: TypingTask.ID, withTextSubmittion submit: String) -> EventLoopFuture<TaskAnswer> 
```

### `modifyContent(forID:)`

``` swift
public func modifyContent(forID taskID: Task.ID) -> EventLoopFuture<TypingTask.ModifyContent> 
```

### `forceDelete(taskID:by:)`

``` swift
public func forceDelete(taskID: Task.ID, by user: User) -> EventLoopFuture<Void> 
```

### `allTaskAnswers(for:)`

``` swift
public func allTaskAnswers(for subjectID: Subject.ID) -> EventLoopFuture<[TypingTask.AnswerResult]> 
```
