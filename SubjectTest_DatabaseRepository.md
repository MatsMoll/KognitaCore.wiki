# SubjectTest.DatabaseRepository

A database implementation of a `SubjectTestRepository`

``` swift
public struct DatabaseRepository: SubjectTestRepositoring, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`SubjectTestRepositoring`](./SubjectTestRepositoring)

## Properties

### `database`

The database to connect to

``` swift
public let database: Database
```

## Methods

### `deleteModelWith(id:by:)`

``` swift
public func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void> 
```

### `find(_:)`

``` swift
public func find(_ id: Int) -> EventLoopFuture<SubjectTest?> 
```

### `find(_:or:)`

``` swift
public func find(_ id: Int, or error: Error) -> EventLoopFuture<SubjectTest> 
```

### `create(from:by:)`

``` swift
public func create(from content: SubjectTest.Create.Data, by user: User?) throws -> EventLoopFuture<SubjectTest> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: SubjectTest.Update.Data, by user: User) throws -> EventLoopFuture<SubjectTest> 
```

### `enter(test:with:by:)`

``` swift
public func enter(test: SubjectTest, with request: SubjectTest.Enter.Request, by user: User) -> EventLoopFuture<TestSession> 
```

### `open(test:by:)`

``` swift
public func open(test: SubjectTest, by user: User) throws -> EventLoopFuture<SubjectTest> 
```

### `userCompletionStatus(in:user:)`

``` swift
public func userCompletionStatus(in test: SubjectTest, user: User) throws -> EventLoopFuture<CompletionStatus> 
```

### `taskWith(id:in:for:)`

``` swift
public func taskWith(id: Int, in session: TestSessionRepresentable, for user: User) throws -> EventLoopFuture<SubjectTest.MultipleChoiseTaskContent> 
```

### `results(for:user:)`

``` swift
public func results(for test: SubjectTest, user: User) throws -> EventLoopFuture<Results> 
```

### `currentlyOpenTest(for:)`

``` swift
public func currentlyOpenTest(for user: User) throws -> EventLoopFuture<SubjectTest.UserOverview?> 
```

### `currentlyOpenTest(in:user:)`

``` swift
public func currentlyOpenTest(in subject: Subject, user: User) throws -> EventLoopFuture<SubjectTest.UserOverview?> 
```

### `all(in:for:)`

``` swift
public func all(in subject: Subject, for user: User) throws -> EventLoopFuture<[SubjectTest]> 
```

### `taskIDsFor(testID:)`

``` swift
public func taskIDsFor(testID id: SubjectTest.ID) throws -> EventLoopFuture<[Task.ID]> 
```

### `firstTaskID(testID:)`

``` swift
public func firstTaskID(testID: SubjectTest.ID) throws -> EventLoopFuture<Int?> 
```

### `end(test:by:)`

``` swift
public func end(test: SubjectTest, by user: User) throws -> EventLoopFuture<Void> 
```

### `scoreHistogram(for:user:)`

``` swift
public func scoreHistogram(for test: SubjectTest, user: User) throws -> EventLoopFuture<SubjectTest.ScoreHistogram> 
```

### `detailedUserResults(for:maxScore:user:)`

``` swift
public func detailedUserResults(for test: SubjectTest, maxScore: Double, user: User) throws -> EventLoopFuture<[UserResult]> 
```

### `isOpen(testID:)`

``` swift
public func isOpen(testID: SubjectTest.ID) -> EventLoopFuture<Bool> 
```

### `stats(for:)`

``` swift
public func stats(for subject: Subject) throws -> EventLoopFuture<[SubjectTest.DetailedResult]> 
```
