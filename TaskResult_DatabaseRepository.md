# TaskResult.DatabaseRepository

``` swift
public struct DatabaseRepository: TaskResultRepositoring 
```

## Inheritance

[`TaskResultRepositoring`](./TaskResultRepositoring)

## Initializers

### `init(database:repositories:)`

``` swift
public init(database: Database, repositories: RepositoriesRepresentable) 
```

## Methods

### `getResults()`

``` swift
public func getResults() -> EventLoopFuture<[UserResultOverview]> 
```

### `getAllResults(for:)`

``` swift
public func getAllResults(for userId: User.ID) -> EventLoopFuture<[TaskResult]> 
```

### `numberOfCompletedTasks()`

``` swift
public func numberOfCompletedTasks() -> EventLoopFuture<Int> 
```

### `getSpaceRepetitionTask(for:sessionID:)`

``` swift
public func getSpaceRepetitionTask(for userID: User.ID, sessionID: PracticeSession.ID) -> EventLoopFuture<SpaceRepetitionTask?> 
```

### `getAllResultsContent(for:limit:)`

``` swift
public func getAllResultsContent(for user: User, limit: Int = 2) -> EventLoopFuture<[TopicResultContent]> 
```

### `getAmountHistory(for:numberOfWeeks:)`

``` swift
public func getAmountHistory(for user: User, numberOfWeeks: Int = 4) -> EventLoopFuture<[TaskResult.History]> 
```

### `getAmountHistory(for:in:numberOfWeeks:)`

``` swift
public func getAmountHistory(for user: User, in subjectId: Subject.ID, numberOfWeeks: Int = 4) -> EventLoopFuture<[TaskResult.History]> 
```

### `createResult(from:userID:with:)`

``` swift
public func createResult(from result: TaskSubmitResultRepresentable, userID: User.ID, with sessionID: Sessions.ID?) -> EventLoopFuture<TaskResult> 
```

### `updateResult(with:userID:with:)`

``` swift
public func updateResult(with result: TaskSubmitResultRepresentable, userID: User.ID, with sessionID: Sessions.ID?) -> EventLoopFuture<UpdateResultOutcom> 
```

### `getUserLevel(for:in:)`

``` swift
public func getUserLevel(for userId: User.ID, in topics: [Topic.ID]) -> EventLoopFuture<[Topic.UserLevel]> 
```

### `getUserLevel(in:userId:)`

``` swift
public func getUserLevel(in subject: Subject, userId: User.ID) -> EventLoopFuture<User.SubjectLevel> 
```

### `getLastResult(for:by:)`

``` swift
public func getLastResult(for taskID: Task.ID, by userId: User.ID) -> EventLoopFuture<TaskResult?> 
```

### `exportResults()`

``` swift
public func exportResults() -> EventLoopFuture<[TaskResult.Answer]> 
```

### `getResult(for:by:sessionID:)`

``` swift
public func getResult(for taskID: Task.ID, by userID: User.ID, sessionID: Int) -> EventLoopFuture<TaskResult?> 
```

### `recommendedRecap(for:upperBoundDays:lowerBoundDays:limit:)`

``` swift
public func recommendedRecap(for userID: User.ID, upperBoundDays: Int, lowerBoundDays: Int, limit: Int) -> EventLoopFuture<[RecommendedRecap]> 
```

### `completionInExamWith(ids:userID:)`

``` swift
public func completionInExamWith(ids: [Exam.ID], userID: User.ID) -> EventLoopFuture<[Exam.Completion]> 
```
