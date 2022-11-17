# TaskSolution.DatabaseRepository

``` swift
public struct DatabaseRepository: TaskSolutionRepositoring, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`TaskSolutionRepositoring`](./TaskSolutionRepositoring)

## Initializers

### `init(database:userRepository:)`

``` swift
public init(database: Database, userRepository: UserRepository) 
```

## Properties

### `database`

``` swift
public let database: Database
```

## Methods

### `create(from:by:)`

``` swift
public func create(from content: TaskSolution.Create.Data, by user: User?) throws -> EventLoopFuture<TaskSolution> 
```

### `solutions(for:for:)`

``` swift
public func solutions(for taskID: Task.ID, for user: User) -> EventLoopFuture<[TaskSolution.Response]> 
```

### `solutionsFor(subjectID:)`

``` swift
public func solutionsFor(subjectID: Subject.ID) -> EventLoopFuture<[TaskSolution]> 
```

### `upvote(for:by:)`

``` swift
public func upvote(for solutionID: TaskSolution.ID, by user: User) throws -> EventLoopFuture<Void> 
```

### `revokeVote(for:by:)`

``` swift
public func revokeVote(for solutionID: TaskSolution.ID, by user: User) throws -> EventLoopFuture<Void> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: TaskSolution.Update.Data, by user: User) throws -> EventLoopFuture<TaskSolution> 
```

### `deleteModelWith(id:by:)`

``` swift
public func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void> 
```

### `approve(for:by:)`

``` swift
public func approve(for solutionID: TaskSolution.ID, by user: User) throws -> EventLoopFuture<Void> 
```

### `unverifiedSolutions(in:for:)`

Should be in `TaskSolutionRepositoring`

``` swift
public func unverifiedSolutions(in subjectID: Subject.ID, for moderator: User) throws -> EventLoopFuture<[TaskSolution.Unverified]> 
```
