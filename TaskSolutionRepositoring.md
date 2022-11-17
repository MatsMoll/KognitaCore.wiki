# TaskSolutionRepositoring

``` swift
public protocol TaskSolutionRepositoring: DeleteModelRepository 
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### create(from:​by:​)

``` swift
func create(from content: TaskSolution.Create.Data, by user: User?) throws -> EventLoopFuture<TaskSolution>
```

### updateModelWith(id:​to:​by:​)

``` swift
func updateModelWith(id: Int, to data: TaskSolution.Update.Data, by user: User) throws -> EventLoopFuture<TaskSolution>
```

### solutions(for:​for:​)

``` swift
func solutions(for taskID: Task.ID, for user: User) -> EventLoopFuture<[TaskSolution.Response]>
```

### upvote(for:​by:​)

Upvote a solution

``` swift
func upvote(for solutionID: TaskSolution.ID, by user: User) throws -> EventLoopFuture<Void>
```

### revokeVote(for:​by:​)

Downvote/revoke vote on a solution

``` swift
func revokeVote(for solutionID: TaskSolution.ID, by user: User) throws -> EventLoopFuture<Void>
```

### approve(for:​by:​)

Approves a `TaskSolution`

``` swift
func approve(for solutionID: TaskSolution.ID, by user: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - solutionID: The `TaskSolutions`s id
  - user: The user approving the solution
  - conn: The database connection

### unverifiedSolutions(in:​for:​)

``` swift
func unverifiedSolutions(in subjectID: Subject.ID, for moderator: User) throws -> EventLoopFuture<[TaskSolution.Unverified]>
```

### solutionsFor(subjectID:​)

``` swift
func solutionsFor(subjectID: Subject.ID) -> EventLoopFuture<[TaskSolution]>
```
