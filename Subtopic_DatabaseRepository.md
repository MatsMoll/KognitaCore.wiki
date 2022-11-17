# Subtopic.DatabaseRepository

``` swift
public struct DatabaseRepository: SubtopicRepositoring, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`SubtopicRepositoring`](./SubtopicRepositoring)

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
public func create(from content: Subtopic.Create.Data, by user: User?) throws -> EventLoopFuture<Subtopic> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: Subtopic.Update.Data, by user: User) throws -> EventLoopFuture<Subtopic> 
```

### `deleteModelWith(id:by:)`

``` swift
public func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void> 
```

### `find(_:)`

``` swift
public func find(_ id: Subtopic.ID) -> EventLoopFuture<Subtopic?> 
```

### `find(_:or:)`

``` swift
public func find(_ id: Int, or error: Error) -> EventLoopFuture<Subtopic> 
```

### `getSubtopics(in:)`

``` swift
public func getSubtopics(in topic: Topic) throws -> EventLoopFuture<[Subtopic]> 
```

### `subtopics(with:)`

``` swift
public func subtopics(with topicID: Topic.ID) -> EventLoopFuture<[Subtopic]> 
```
