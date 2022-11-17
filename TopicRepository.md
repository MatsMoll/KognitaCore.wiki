# TopicRepository

The functionality needed for a repository that handels `Topic`'s

``` swift
public protocol TopicRepository: DeleteModelRepository 
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### all()

Return all the `Topic`'s

``` swift
func all() throws -> EventLoopFuture<[Topic]>
```

### find(\_:​or:​)

Return a topic with a given id

``` swift
func find(_ id: Topic.ID, or error: Error) -> EventLoopFuture<Topic>
```

#### Parameters

  - id: The id assosiated with the `Topic`
  - error: The error to throw if the `Topic` do not exist

### create(from:​by:​)

Creates a `Topic`

``` swift
func create(from content: Topic.Create.Data, by user: User?) throws -> EventLoopFuture<Topic.Create.Response>
```

#### Parameters

  - content: The data assosiated with the `Topic`
  - user: The user creating the `Topic`

### updateModelWith(id:​to:​by:​)

Updatedes a `Topic`

``` swift
func updateModelWith(id: Int, to data: Topic.Update.Data, by user: User) throws -> EventLoopFuture<Topic.Update.Response>
```

#### Parameters

  - id: The id of the topic to update
  - data: The data defining what to update it to
  - user: The user updating the data

### getTopicsWith(subjectID:​)

Returns the topics for a given subject id

``` swift
func getTopicsWith(subjectID: Subject.ID) -> EventLoopFuture<[Topic]>
```

#### Parameters

  - subjectID: The id of the subject

### exportTasks(in:​)

Exports all the data in a Topic

``` swift
func exportTasks(in topic: Topic) throws -> EventLoopFuture<Topic.Export>
```

#### Parameters

  - topic: The topic to export the data for

### exportTopics(in:​)

Exports all the data in a given subject

``` swift
func exportTopics(in subject: Subject) throws -> EventLoopFuture<Subject.Export>
```

#### Parameters

  - subject: The subject to export for

### importContent(from:​in:​resourceMap:​)

Import topic content into a given subject

``` swift
func importContent(from content: Topic.Import, in subjectID: Subject.ID, resourceMap: [Resource.ID: Resource.ID]) -> EventLoopFuture<Void>
```

#### Parameters

  - content: The topic content to import
  - subjectID: The subject to import it into

### importContent(from:​in:​resourceMap:​)

Import the subtopic content for a gicen topic

``` swift
func importContent(from content: Subtopic.Import, in topic: Topic, resourceMap: [Resource.ID: Resource.ID]) throws -> EventLoopFuture<Void>
```

#### Parameters

  - content: The subtopic data to import
  - topic: The topic to import it into

### getTopicsWithTaskCount(withSubjectID:​)

Return more detailed Topic data containing the number of tasks in each topic for a given subject id

``` swift
func getTopicsWithTaskCount(withSubjectID subjectID: Subject.ID) throws -> EventLoopFuture<[Topic.WithTaskCount]>
```

#### Parameters

  - subjectID: The subject to return the `Topic`s for

### topicsWithSubtopics(subjectID:​)

Return the subtopics together with the different topics for a given subject id

``` swift
func topicsWithSubtopics(subjectID: Subject.ID) -> EventLoopFuture<[Topic.WithSubtopics]>
```

#### Parameters

  - subjectID: The subject id to get the topics for

### save(topics:​forSubjectID:​user:​)

Save the different `Topic`s into a subject

``` swift
func save(topics: [Topic], forSubjectID subjectID: Subject.ID, user: User) -> EventLoopFuture<Void>
```

#### Parameters

  - topics: The topics to save
  - subjectID: The subject id to save the topics to
  - user: The user wanting to save the topics

### topicFor(taskID:​)

Returns the topic for a given task id

``` swift
func topicFor(taskID: Task.ID) -> EventLoopFuture<Topic>
```

#### Parameters

  - taskID: The task id to fetch the topic for
