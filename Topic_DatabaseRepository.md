# Topic.DatabaseRepository

A Database implementatino of a `TopicRepository`

``` swift
public struct DatabaseRepository: DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`TopicRepository`](./TopicRepository)

## Properties

### `database`

The database to connect to

``` swift
public let database: Database
```

### `logger`

A logger to use

``` swift
public let logger: Logger
```

## Methods

### `deleteModelWith(id:by:)`

``` swift
public func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: Topic.Update.Data, by user: User) throws -> EventLoopFuture<Topic> 
```

### `all()`

``` swift
public func all() throws -> EventLoopFuture<[Topic]> 
```

### `find(_:)`

``` swift
public func find(_ id: Int) -> EventLoopFuture<Topic?> 
```

### `find(_:or:)`

``` swift
public func find(_ id: Int, or error: Error) -> EventLoopFuture<Topic> 
```

### `topicFor(taskID:)`

``` swift
public func topicFor(taskID: Task.ID) -> EventLoopFuture<Topic> 
```

### `create(from:by:)`

``` swift
public func create(from content: Topic.Create.Data, by user: User?) throws -> EventLoopFuture<Topic.Create.Response> 
```

### `topicsWithSubtopics(subjectID:)`

``` swift
public func topicsWithSubtopics(subjectID: Subject.ID) -> EventLoopFuture<[Topic.WithSubtopics]> 
```

### `subtopics(in:)`

``` swift
public func subtopics(in topic: Topic) throws -> EventLoopFuture<[Subtopic]> 
```

### `subtopics(with:)`

``` swift
public func subtopics(with topicID: Topic.ID) -> EventLoopFuture<[Subtopic]> 
```

### `content(for:)`

``` swift
public func content(for topic: Topic) throws -> EventLoopFuture<Topic> 
```

### `getAll()`

``` swift
public func getAll() -> EventLoopFuture<[Topic]> 
```

### `getTopicsWith(subjectID:)`

``` swift
public func getTopicsWith(subjectID: Subject.ID) -> EventLoopFuture<[Topic]> 
```

### `getTopicsWithTaskCount(withSubjectID:)`

``` swift
public func getTopicsWithTaskCount(withSubjectID subjectID: Subject.ID) -> EventLoopFuture<[Topic.WithTaskCount]> 
```

### `exportTopics(in:)`

``` swift
public func exportTopics(in subject: Subject) throws -> EventLoopFuture<Subject.Export> 
```

### `exportTasks(in:)`

``` swift
public func exportTasks(in topic: Topic) throws -> EventLoopFuture<Topic.Export> 
```

### `exportTasks(in:)`

``` swift
public func exportTasks(in subtopic: Subtopic) throws -> EventLoopFuture<Subtopic.Export> 
```

### `importContent(from:in:resourceMap:)`

``` swift
public func importContent(from content: Topic.Import, in subjectID: Subject.ID, resourceMap: [Resource.ID: Resource.ID]) -> EventLoopFuture<Void> 
```

### `importContent(from:in:resourceMap:)`

``` swift
public func importContent(from content: Subtopic.Import, in topic: Topic, resourceMap: [Resource.ID: Resource.ID]) throws -> EventLoopFuture<Void> 
```

### `save(topics:forSubjectID:user:)`

``` swift
public func save(topics: [Topic], forSubjectID subjectID: Subject.ID, user: User) -> EventLoopFuture<Void> 
```
