# PracticeSession.DatabaseRepository

A database implementation a `PracticeSessionRepository`

``` swift
public struct DatabaseRepository: DatabaseConnectableRepository 
```

## Inheritance

[`PracticeSessionRepository`](./PracticeSessionRepository), [`DatabaseConnectableRepository`](./DatabaseConnectableRepository)

## Properties

### `database`

The database to use

``` swift
public let database: Database
```

## Methods

### `end(sessionID:for:)`

``` swift
public func end(sessionID: PracticeSession.ID, for user: User) -> EventLoopFuture<Void> 
```

### `find(_:)`

``` swift
public func find(_ id: Int) -> EventLoopFuture<PracticeSessionRepresentable> 
```

### `sessionWith(id:isOwnedBy:)`

``` swift
public func sessionWith(id: PracticeSession.ID, isOwnedBy userID: User.ID) -> EventLoopFuture<Bool> 
```

### `create(from:by:)`

``` swift
public func create(from content: PracticeSession.Create.Data, by user: User) throws -> EventLoopFuture<PracticeSession.Create.Response> 
```

### `subtopics(in:)`

``` swift
public func subtopics(in session: PracticeSessionRepresentable) throws -> EventLoopFuture<[Subtopic]> 
```

### `assignTask(to:)`

``` swift
public func assignTask(to session: PracticeSessionRepresentable) throws -> EventLoopFuture<Void> 
```

### `assignTask(to:)`

``` swift
public func assignTask(to sessionID: PracticeSession.ID) throws -> EventLoopFuture<Void> 
```

### `assignUncompletedTask(to:)`

``` swift
public func assignUncompletedTask(to session: PracticeSessionRepresentable) throws -> EventLoopFuture<Void> 
```

### `assignUncompletedTask(to:)`

``` swift
public func assignUncompletedTask(to sessionID: PracticeSession.ID) -> EventLoopFuture<Void> 
```

### `currentTaskIndex(in:)`

``` swift
public func currentTaskIndex(in session: PracticeSessionRepresentable) throws -> EventLoopFuture<Int> 
```

### `currentTaskIndex(in:)`

``` swift
public func currentTaskIndex(in sessionID: PracticeSession.ID) -> EventLoopFuture<Int> 
```

### `currentActiveTask(in:)`

``` swift
public func currentActiveTask(in session: PracticeSession) throws -> EventLoopFuture<TaskType> 
```

### `taskAt(index:in:)`

``` swift
public func taskAt(index: Int, in sessionID: PracticeSession.ID) throws -> EventLoopFuture<TaskType> 
```

### `taskID(index:in:)`

``` swift
public func taskID(index: Int, in sessionID: PracticeSession.ID) -> EventLoopFuture<Task.ID> 
```

### `tasksWith(sessionID:)`

``` swift
public func tasksWith(sessionID: PracticeSession.ID) -> EventLoopFuture<[Task.ID]> 
```

### `submit(_:in:by:)`

``` swift
public func submit(_ submit: MultipleChoiceTask.Submit, in session: PracticeSessionRepresentable, by user: User) throws -> EventLoopFuture<TaskSessionResult<[MultipleChoiceTaskChoice.Result]>> 
```

### `submit(_:in:by:)`

``` swift
public func submit(_ submit: TypingTask.Submit, in session: PracticeSessionRepresentable, by user: User) throws -> EventLoopFuture<TaskSessionResult<TypingTask.Submit>> 
```

### `update(_:in:userID:)`

``` swift
public func update(_ submit: TypingTask.Submit, in sessionID: PracticeSession.ID, userID: User.ID) -> EventLoopFuture<UpdateResultOutcom> 
```

### `end(_:for:)`

``` swift
public func end(_ session: PracticeSessionRepresentable, for user: User) -> EventLoopFuture<PracticeSessionRepresentable> 
```

### `goalProgress(in:)`

``` swift
public func goalProgress(in sessionID: PracticeSession.ID) -> EventLoopFuture<Int> 
```

### `getResult(for:)`

``` swift
public func getResult(for sessionID: PracticeSession.ID) throws -> EventLoopFuture<[Sessions.TaskResult]> 
```

### `getSessions(for:)`

``` swift
public func getSessions(for user: User) throws -> EventLoopFuture<[PracticeSession.Overview]> 
```

### `save(answer:to:)`

``` swift
public func save(answer: TaskAnswer, to sessionID: PracticeSession.ID) throws -> EventLoopFuture<Void> 
```

### `extend(session:for:)`

``` swift
public func extend(session sessionID: PracticeSession.ID, for user: User) throws -> EventLoopFuture<Void> 
```
