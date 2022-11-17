# ResourceRepository

``` swift
public protocol ResourceRepository 
```

## Requirements

### create(resource:​by:​)

``` swift
func create(resource: Resource.Create, by userID: User.ID) -> EventLoopFuture<Resource.ID>
```

### create(video:​by:​)

``` swift
func create(video: VideoResource.Create.Data, by userID: User.ID) -> EventLoopFuture<Resource.ID>
```

### create(book:​by:​)

``` swift
func create(book: BookResource.Create.Data, by userID: User.ID) -> EventLoopFuture<Resource.ID>
```

### create(article:​by:​)

``` swift
func create(article: ArticleResource.Create.Data, by userID: User.ID) -> EventLoopFuture<Resource.ID>
```

### connect(subtopicID:​to:​)

``` swift
func connect(subtopicID: Subtopic.ID, to resourceID: Resource.ID) -> EventLoopFuture<Void>
```

### disconnect(subtopicID:​from:​)

``` swift
func disconnect(subtopicID: Subtopic.ID, from resourceID: Resource.ID) -> EventLoopFuture<Void>
```

### resourcesFor(subtopicID:​)

``` swift
func resourcesFor(subtopicID: Subtopic.ID) -> EventLoopFuture<[Resource]>
```

### resourcesFor(topicID:​)

``` swift
func resourcesFor(topicID: Topic.ID) -> EventLoopFuture<[Resource]>
```

### connect(taskID:​to:​)

``` swift
func connect(taskID: Task.ID, to resourceID: Resource.ID) -> EventLoopFuture<Void>
```

### disconnect(taskID:​from:​)

``` swift
func disconnect(taskID: Task.ID, from resourceID: Resource.ID) -> EventLoopFuture<Void>
```

### resourcesFor(taskID:​)

``` swift
func resourcesFor(taskID: Task.ID) -> EventLoopFuture<[Resource]>
```

### resourcesFor(taskIDs:​)

``` swift
func resourcesFor(taskIDs: [Task.ID]) -> EventLoopFuture<[Resource]>
```

### connect(termID:​to:​)

``` swift
func connect(termID: Term.ID, to resourceID: Resource.ID) -> EventLoopFuture<Void>
```

### disconnect(termID:​from:​)

``` swift
func disconnect(termID: Term.ID, from resourceID: Resource.ID) -> EventLoopFuture<Void>
```

### resourcesFor(termIDs:​)

``` swift
func resourcesFor(termIDs: [Term.ID]) -> EventLoopFuture<[Resource]>
```

### deleteResourceWith(id:​)

``` swift
func deleteResourceWith(id: Resource.ID) -> EventLoopFuture<Void>
```

### analyseResourcesIn(subjectID:​)

``` swift
func analyseResourcesIn(subjectID: Subject.ID) -> EventLoopFuture<Void>
```
