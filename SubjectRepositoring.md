# SubjectRepositoring

``` swift
public protocol SubjectRepositoring: DeleteModelRepository
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### all()

``` swift
func all() throws -> EventLoopFuture<[Subject]>
```

### find(\_:​or:​)

``` swift
func find(_ id: Subject.ID, or error: Error) -> EventLoopFuture<Subject>
```

### overviewFor(id:​)

``` swift
func overviewFor(id: Subject.ID) -> EventLoopFuture<Subject.Overview>
```

### overviewContaining(subtopicID:​)

``` swift
func overviewContaining(subtopicID: Subtopic.ID) -> EventLoopFuture<Subject.Overview>
```

### create(from:​by:​)

``` swift
func create(from content: Subject.Create.Data, by user: User?) throws -> EventLoopFuture<Subject.Create.Response>
```

### updateModelWith(id:​to:​by:​)

``` swift
func updateModelWith(id: Int, to data: Subject.Update.Data, by user: User) throws -> EventLoopFuture<Subject.Update.Response>
```

### subjectFor(topicID:​)

``` swift
func subjectFor(topicID: Topic.ID) -> EventLoopFuture<Subject>
```

### allSubjects(for:​searchQuery:​)

``` swift
func allSubjects(for user: User, searchQuery: Subject.ListOverview.SearchQuery) -> EventLoopFuture<[Subject.ListOverview]>
```

### allActive(for:​)

``` swift
func allActive(for user: User) throws -> EventLoopFuture<[Subject]>
```

### active(subject:​for:​)

``` swift
func active(subject: Subject, for user: User) throws -> EventLoopFuture<User.ActiveSubject?>
```

### mark(active:​canPractice:​for:​)

``` swift
func mark(active subject: Subject, canPractice: Bool, for user: User) throws -> EventLoopFuture<Void>
```

### mark(inactive:​for:​)

``` swift
func mark(inactive subject: Subject, for user: User) throws -> EventLoopFuture<Void>
```

### grantModeratorPrivilege(for:​in:​by:​)

``` swift
func grantModeratorPrivilege(for userID: User.ID, in subjectID: Subject.ID, by moderator: User) throws -> EventLoopFuture<Void>
```

### revokeModeratorPrivilege(for:​in:​by:​)

``` swift
func revokeModeratorPrivilege(for userID: User.ID, in subjectID: Subject.ID, by moderator: User) throws -> EventLoopFuture<Void>
```

### compendium(for:​filter:​for:​)

``` swift
func compendium(for subjectID: Subject.ID, filter: SubjectCompendiumFilter, for userID: User.ID) throws -> EventLoopFuture<Subject.Compendium>
```

### subjectIDFor(taskIDs:​)

``` swift
func subjectIDFor(taskIDs: [Task.ID]) -> EventLoopFuture<Subject.ID>
```

### subjectIDFor(topicIDs:​)

``` swift
func subjectIDFor(topicIDs: [Topic.ID]) -> EventLoopFuture<Subject.ID>
```

### subjectIDFor(subtopicIDs:​)

``` swift
func subjectIDFor(subtopicIDs: [Subtopic.ID]) -> EventLoopFuture<Subject.ID>
```

### subject(for:​)

``` swift
func subject(for session: PracticeSessionRepresentable) -> EventLoopFuture<Subject>
```

### importContent(\_:​)

``` swift
func importContent(_ content: Subject.Import) -> EventLoopFuture<Subject>
```

### importContent(in:​peerWise:​user:​)

``` swift
func importContent(in subject: Subject, peerWise: [TaskPeerWise], user: User) throws -> EventLoopFuture<Void>
```

### tasksWith(subjectID:​)

``` swift
func tasksWith(subjectID: Subject.ID) -> EventLoopFuture<[GenericTask]>
```

### tasksWith(subjectID:​user:​query:​maxAmount:​withSoftDeleted:​)

``` swift
func tasksWith(subjectID: Subject.ID, user: User, query: TaskOverviewQuery?, maxAmount: Int?, withSoftDeleted: Bool) -> EventLoopFuture<[CreatorTaskContent]>
```
