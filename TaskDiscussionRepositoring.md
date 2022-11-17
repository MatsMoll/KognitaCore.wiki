# TaskDiscussionRepositoring

``` swift
public protocol TaskDiscussionRepositoring 
```

## Requirements

### create(from:​by:​)

``` swift
func create(from content: TaskDiscussion.Create.Data, by user: User?) throws -> EventLoopFuture<TaskDiscussion.Create.Response>
```

### updateModelWith(id:​to:​by:​)

``` swift
func updateModelWith(id: Int, to data: TaskDiscussion.Update.Data, by user: User) throws -> EventLoopFuture<TaskDiscussion.Update.Response>
```

### respond(with:​by:​)

``` swift
func respond(with response: TaskDiscussionResponse.Create.Data, by user: User) throws -> EventLoopFuture<Void>
```

### responses(to:​for:​)

``` swift
func responses(to discussionID: TaskDiscussion.ID, for user: User) throws -> EventLoopFuture<[TaskDiscussionResponse]>
```

### getDiscussions(in:​)

``` swift
func getDiscussions(in taskID: Task.ID) throws -> EventLoopFuture<[TaskDiscussion]>
```

### getUserDiscussions(for:​)

``` swift
func getUserDiscussions(for user: User) throws -> EventLoopFuture<[TaskDiscussion]>
```

### setRecentlyVisited(for:​)

``` swift
func setRecentlyVisited(for user: User) throws -> EventLoopFuture<Bool>
```
