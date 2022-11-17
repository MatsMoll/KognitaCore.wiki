# TestSession.DatabaseRepository

``` swift
public struct DatabaseRepository: TestSessionRepositoring, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`TestSessionRepositoring`](./TestSessionRepositoring)

## Properties

### `database`

``` swift
public let database: Database
```

## Methods

### `sessionReporesentableWith(id:)`

``` swift
public func sessionReporesentableWith(id: TestSession.ID) -> EventLoopFuture<TestSessionRepresentable> 
```

### `testIDFor(id:)`

``` swift
public func testIDFor(id: TestSession.ID) -> EventLoopFuture<SubjectTest.ID> 
```

### `overview(in:for:)`

``` swift
public func overview(in session: TestSessionRepresentable, for user: User) throws -> EventLoopFuture<TestSession.PreSubmitOverview> 
```

### `submit(content:for:by:)`

``` swift
public func submit(content: TypingTask.Submit, for session: TestSessionRepresentable, by user: User) throws -> EventLoopFuture<Void> 
```

### `submit(content:sessionID:by:)`

``` swift
public func submit(content: MultipleChoiceTask.Submit, sessionID: TestSession.ID, by user: User) -> EventLoopFuture<Void> 
```

### `submit(content:for:by:)`

``` swift
public func submit(content: MultipleChoiceTask.Submit, for session: TestSessionRepresentable, by user: User) -> EventLoopFuture<Void> 
```

### `submit(testID:by:)`

``` swift
public func submit(testID: TestSession.ID, by user: User) throws -> EventLoopFuture<Void> 
```

### `createResult(for:)`

``` swift
public func createResult(for session: TestSessionRepresentable) throws -> EventLoopFuture<Void> 
```

### `results(in:for:)`

``` swift
public func results(in sessionID: TestSession.ID, for user: User) -> EventLoopFuture<KognitaModels.TestSession.Results> 
```

### `getSessions(for:)`

``` swift
public func getSessions(for user: User) -> EventLoopFuture<[TestSession.CompletedOverview]> 
```

### `solutions(for:in:pivotID:)`

``` swift
public func solutions(for user: User, in session: TestSessionRepresentable, pivotID: Int) throws -> EventLoopFuture<[TaskSolution.Response]> 
```

### `results(in:pivotID:)`

``` swift
public func results(in session: TestSessionRepresentable, pivotID: Int) throws -> EventLoopFuture<TestSession.DetailedTaskResult> 
```
