# TaskSessionAnswer.DatabaseRepository

``` swift
public struct DatabaseRepository: TaskSessionAnswerRepository, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`TaskSessionAnswerRepository`](./TaskSessionAnswerRepository)

## Properties

### `database`

``` swift
public let database: Database
```

## Methods

### `multipleChoiseAnswers(in:taskID:choices:)`

``` swift
public func multipleChoiseAnswers(in sessionID: Sessions.ID, taskID: Task.ID, choices: [MultipleChoiceTaskChoice]) -> EventLoopFuture<[MultipleChoiceTaskChoice.Answered]> 
```

### `typingTaskAnswer(in:taskID:)`

``` swift
public func typingTaskAnswer(in sessionID: Sessions.ID, taskID: Task.ID) -> EventLoopFuture<TypingTask.Answer?> 
```
