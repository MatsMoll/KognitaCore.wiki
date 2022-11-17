# TaskDiscussion.DatabaseRepository

``` swift
public struct DatabaseRepository: TaskDiscussionRepositoring, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`TaskDiscussionRepositoring`](./TaskDiscussionRepositoring)

## Initializers

### `init(database:)`

``` swift
public init(database: Database) 
```

## Properties

### `database`

``` swift
public let database: Database
```

## Methods

### `getDiscussions(in:)`

``` swift
public func getDiscussions(in taskID: Task.ID) throws -> EventLoopFuture<[TaskDiscussion]> 
```

### `getUserDiscussions(for:)`

``` swift
public func getUserDiscussions(for user: User) throws -> EventLoopFuture<[TaskDiscussion]> 
```

### `setRecentlyVisited(for:)`

``` swift
public func setRecentlyVisited(for user: User) throws -> EventLoopFuture<Bool> 
```

### `create(from:by:)`

``` swift
public func create(from content: TaskDiscussion.Create.Data, by user: User?) throws -> EventLoopFuture<NoData> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: TaskDiscussion.Update.Data, by user: User) throws -> EventLoopFuture<NoData> 
```

### `respond(with:by:)`

``` swift
public func respond(with response: TaskDiscussionResponse.Create.Data, by user: User) throws -> EventLoopFuture<Void> 
```

### `responses(to:for:)`

``` swift
public func responses(to discussionID: TaskDiscussion.ID, for user: User) throws -> EventLoopFuture<[TaskDiscussionResponse]> 
```
