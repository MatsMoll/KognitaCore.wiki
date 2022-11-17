# SubtopicRepositoring

``` swift
public protocol SubtopicRepositoring: DeleteModelRepository 
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### create(from:​by:​)

``` swift
func create(from content: Subtopic.Create.Data, by user: User?) throws -> EventLoopFuture<Subtopic.Create.Response>
```

### updateModelWith(id:​to:​by:​)

``` swift
func updateModelWith(id: Int, to data: Subtopic.Update.Data, by user: User) throws -> EventLoopFuture<Subtopic.Update.Response>
```

### find(\_:​)

``` swift
func find(_ id: Subtopic.ID) -> EventLoopFuture<Subtopic?>
```

### find(\_:​or:​)

``` swift
func find(_ id: Subtopic.ID, or error: Error) -> EventLoopFuture<Subtopic>
```

### getSubtopics(in:​)

``` swift
func getSubtopics(in topic: Topic) throws -> EventLoopFuture<[Subtopic]>
```

### subtopics(with:​)

``` swift
func subtopics(with topicID: Topic.ID) -> EventLoopFuture<[Subtopic]>
```
