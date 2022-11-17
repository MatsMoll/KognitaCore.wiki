# Subject.DatabaseRepository

``` swift
public struct DatabaseRepository: SubjectRepositoring, DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`SubjectRepositoring`](./SubjectRepositoring)

## Properties

### `database`

``` swift
public let database: Database
```

## Methods

### `tasksWith(subjectID:)`

``` swift
public func tasksWith(subjectID: Subject.ID) -> EventLoopFuture<[GenericTask]> 
```

### `create(from:by:)`

``` swift
public func create(from content: Subject.Create.Data, by user: User?) throws -> EventLoopFuture<Subject> 
```

### `deleteModelWith(id:by:)`

``` swift
public func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void> 
```

### `updateModelWith(id:to:by:)`

``` swift
public func updateModelWith(id: Int, to data: Subject.Update.Data, by user: User) throws -> EventLoopFuture<Subject> 
```

### `all()`

``` swift
public func all() throws -> EventLoopFuture<[Subject]> 
```

### `find(_:)`

``` swift
public func find(_ id: Int) -> EventLoopFuture<Subject?> 
```

### `find(_:or:)`

``` swift
public func find(_ id: Int, or error: Error) -> EventLoopFuture<Subject> 
```

### `subjectFor(topicID:)`

Fetches the subject for a given topic

``` swift
public func subjectFor(topicID: Topic.ID) -> EventLoopFuture<Subject> 
```

#### Parameters

  - topicID: The topic id
  - conn: The database connection

#### Returns

A future `Subject`

### `subject(for:)`

``` swift
public func subject(for session: PracticeSessionRepresentable) -> EventLoopFuture<Subject> 
```

### `getSubjectWith(id:)`

``` swift
public func getSubjectWith(id: Subject.ID) -> EventLoopFuture<Subject> 
```

### `getSubject(in:)`

``` swift
public func getSubject(in topic: Topic) -> EventLoopFuture<Subject> 
```

### `importContent(_:)`

``` swift
public func importContent(_ content: Subject.Import) -> EventLoopFuture<Subject> 
```

### `importContent(in:peerWise:user:)`

``` swift
public func importContent(in subject: Subject, peerWise: [TaskPeerWise], user: User) throws -> EventLoopFuture<Void> 
```

### `allActive(for:)`

``` swift
public func allActive(for userID: User.ID) -> EventLoopFuture<[Subject]> 
```

### `subjectIDFor(taskIDs:)`

``` swift
public func subjectIDFor(taskIDs: [Int]) -> EventLoopFuture<Subject.ID> 
```

### `subjectIDFor(topicIDs:)`

``` swift
public func subjectIDFor(topicIDs: [Topic.ID]) -> EventLoopFuture<Subject.ID> 
```

### `subjectIDFor(subtopicIDs:)`

``` swift
public func subjectIDFor(subtopicIDs: [Subtopic.ID]) -> EventLoopFuture<Subject.ID> 
```

### `mark(inactive:for:)`

``` swift
public func mark(inactive subject: Subject, for user: User) throws -> EventLoopFuture<Void> 
```

### `mark(active:canPractice:for:)`

``` swift
public func mark(active subjectID: Subject.ID, canPractice: Bool, for userID: User.ID) -> EventLoopFuture<Void> 
```

### `grantModeratorPrivilege(for:in:by:)`

``` swift
public func grantModeratorPrivilege(for userID: User.ID, in subjectID: Subject.ID, by moderator: User) throws -> EventLoopFuture<Void> 
```

### `revokeModeratorPrivilege(for:in:by:)`

``` swift
public func revokeModeratorPrivilege(for userID: User.ID, in subjectID: Subject.ID, by moderator: User) throws -> EventLoopFuture<Void> 
```

### `active(subject:for:)`

``` swift
public func active(subject: Subject, for user: User) throws -> EventLoopFuture<User.ActiveSubject?> 
```

### `allSubjects(for:searchQuery:)`

``` swift
public func allSubjects(for userID: User.ID?, searchQuery: Subject.ListOverview.SearchQuery?) -> EventLoopFuture<[Subject.ListOverview]> 
```

### `compendium(for:filter:for:)`

``` swift
public func compendium(for subjectID: Subject.ID, filter: SubjectCompendiumFilter, for userID: User.ID) throws -> EventLoopFuture<Subject.Compendium> 
```

### `overviewFor(id:)`

``` swift
public func overviewFor(id: Subject.ID) -> EventLoopFuture<Subject.Overview> 
```

### `overviewContaining(subtopicID:)`

``` swift
public func overviewContaining(subtopicID: Subtopic.ID) -> EventLoopFuture<Subject.Overview> 
```

### `creatorTasksWith(subjectID:)`

``` swift
public func creatorTasksWith(subjectID: Subject.ID) -> EventLoopFuture<[CreatorTaskContent]> 
```

### `tasksWith(subjectID:user:query:maxAmount:withSoftDeleted:)`

``` swift
public func tasksWith(subjectID: Subject.ID, user: User, query: TaskOverviewQuery?, maxAmount: Int?, withSoftDeleted: Bool) -> EventLoopFuture<[CreatorTaskContent]> 
```

### `feideSubjects(for:)`

``` swift
public func feideSubjects(for userID: User.ID) -> EventLoopFuture<[User.FeideSubject]> 
```

### `save(subjects:for:)`

``` swift
public func save(subjects: [Feide.Subject], for userID: User.ID) -> EventLoopFuture<Void> 
```

### `update(potensialSubjects:for:)`

``` swift
public func update(potensialSubjects: [User.FeideSubject.Update], for userID: User.ID) -> EventLoopFuture<Void> 
```
