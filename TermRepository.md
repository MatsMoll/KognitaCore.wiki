# TermRepository

``` swift
public protocol TermRepository 
```

## Requirements

### create(term:​)

``` swift
func create(term: Term.Create.Data) -> EventLoopFuture<Term.ID>
```

### updateTermWith(id:​to:​)

``` swift
func updateTermWith(id: Term.ID, to data: Term.Create.Data) -> EventLoopFuture<Void>
```

### deleteTermWith(id:​)

``` swift
func deleteTermWith(id: Term.ID) -> EventLoopFuture<Void>
```

### generateMultipleChoiceTasksWith(termIDs:​toSubtopicID:​)

``` swift
func generateMultipleChoiceTasksWith(termIDs: Set<Term.ID>, toSubtopicID subtopicID: Subject.ID) -> EventLoopFuture<Void>
```

### allWith(subtopicID:​)

``` swift
func allWith(subtopicID: Subtopic.ID) -> EventLoopFuture<[Term]>
```

### allWith(subtopicIDs:​)

``` swift
func allWith(subtopicIDs: Set<Subtopic.ID>) -> EventLoopFuture<[Term]>
```

### allWith(topicID:​)

``` swift
func allWith(topicID: Topic.ID) -> EventLoopFuture<[Term]>
```

### allWith(subjectID:​)

``` swift
func allWith(subjectID: Subject.ID) -> EventLoopFuture<[Term]>
```

### with(id:​)

``` swift
func with(id: Term.ID) -> EventLoopFuture<Term>
```

### importContent(term:​for:​resourceMap:​)

``` swift
func importContent(term: Term.Import, for subtopicID: Subtopic.ID, resourceMap: [Resource.ID: Resource.ID]) -> EventLoopFuture<Void>
```
