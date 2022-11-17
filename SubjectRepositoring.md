# SubjectRepositoring

The functionality needed for to controll the subject functionality

``` swift
public protocol SubjectRepositoring: DeleteModelRepository 
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### all()

Returns all the differnet subjects

``` swift
func all() throws -> EventLoopFuture<[Subject]>
```

### find(\_:​or:​)

Returns a subject for a given id

``` swift
func find(_ id: Subject.ID, or error: Error) -> EventLoopFuture<Subject>
```

#### Parameters

  - id: The id of the subject
  - error: The Error to throw if the subject is not found

### overviewFor(id:​)

Returns an overview for a given subject id

``` swift
func overviewFor(id: Subject.ID) -> EventLoopFuture<Subject.Overview>
```

#### Parameters

  - id: The id of the subject

### overviewContaining(subtopicID:​)

Returns a overview of a subject for a given subtopicID

``` swift
func overviewContaining(subtopicID: Subtopic.ID) -> EventLoopFuture<Subject.Overview>
```

#### Parameters

  - subtopicID: The subtopic id

### create(from:​by:​)

Creates a new subject

``` swift
func create(from content: Subject.Create.Data, by user: User?) throws -> EventLoopFuture<Subject.Create.Response>
```

#### Parameters

  - content: The content needed to create a new subject
  - user: The user creating the subject

### updateModelWith(id:​to:​by:​)

Update a existing subject

``` swift
func updateModelWith(id: Int, to data: Subject.Update.Data, by user: User) throws -> EventLoopFuture<Subject.Update.Response>
```

#### Parameters

  - id: The id for the subject to update
  - data: The data to update the subject to
  - user: The user updating the subject

### subjectFor(topicID:​)

Returns the subject for a given topic id

``` swift
func subjectFor(topicID: Topic.ID) -> EventLoopFuture<Subject>
```

#### Parameters

  - topicID: The topic id

### allSubjects(for:​searchQuery:​)

Returns all subjects for a given user

``` swift
func allSubjects(for userID: User.ID?, searchQuery: Subject.ListOverview.SearchQuery?) -> EventLoopFuture<[Subject.ListOverview]>
```

#### Parameters

  - user: The user requesting the subjects
  - searchQuery: A search query if wanted

### allActive(for:​)

Returns all the active subjects for a user

``` swift
func allActive(for userID: User.ID) -> EventLoopFuture<[Subject]>
```

#### Parameters

  - userID: The id of the user making the request

### active(subject:​for:​)

Returns the information stored for an active subject if it exists

``` swift
func active(subject: Subject, for user: User) throws -> EventLoopFuture<User.ActiveSubject?>
```

#### Parameters

  - subject: The subject to fetch the info for
  - user: The user requesting the data

### mark(active:​canPractice:​for:​)

Mark a subject as active

``` swift
func mark(active subjectID: Subject.ID, canPractice: Bool, for userID: User.ID) -> EventLoopFuture<Void>
```

#### Parameters

  - subjectID: The subject to mark
  - canPractice: If the user can practice in the subject
  - userID: The user making the request

### mark(inactive:​for:​)

Make a subject inactive

``` swift
func mark(inactive subject: Subject, for user: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - subject: The subject to mark
  - user: The user making the request

### grantModeratorPrivilege(for:​in:​by:​)

Grant a user moderator privilege

``` swift
func grantModeratorPrivilege(for userID: User.ID, in subjectID: Subject.ID, by moderator: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - userID: The user to grant the privelage for
  - subjectID: The id of the subject to grant the privelage for
  - moderator: A exisitng moderator

### revokeModeratorPrivilege(for:​in:​by:​)

Revoe a moderator privelage

``` swift
func revokeModeratorPrivilege(for userID: User.ID, in subjectID: Subject.ID, by moderator: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - userID: The id of the user to revoke the privelage for
  - subjectID: The id of the subject to revoke it in
  - moderator: An existing moderator

### compendium(for:​filter:​for:​)

Return a compendium in a subject

``` swift
func compendium(for subjectID: Subject.ID, filter: SubjectCompendiumFilter, for userID: User.ID) throws -> EventLoopFuture<Subject.Compendium>
```

#### Parameters

  - subjectID: The id of the subject to return the compendium for
  - filter: A filter if wanted
  - userID: The id of the user makeing the request

### subjectIDFor(taskIDs:​)

Returns the subject id for a given taskIDs

``` swift
func subjectIDFor(taskIDs: [Task.ID]) -> EventLoopFuture<Subject.ID>
```

#### Parameters

  - taskIDs: The taskIDs

### subjectIDFor(topicIDs:​)

Returns the subject id for a set of topic ids

``` swift
func subjectIDFor(topicIDs: [Topic.ID]) -> EventLoopFuture<Subject.ID>
```

#### Parameters

  - topicIDs: The topic ids

### subjectIDFor(subtopicIDs:​)

Returns the subject id for a set of subtopic ids

``` swift
func subjectIDFor(subtopicIDs: [Subtopic.ID]) -> EventLoopFuture<Subject.ID>
```

#### Parameters

  - subtopicIDs: The subtopic ids

### subject(for:​)

Returns the subject for a given session

``` swift
func subject(for session: PracticeSessionRepresentable) -> EventLoopFuture<Subject>
```

#### Parameters

  - session: The session

### importContent(\_:​)

Imports a new Subject

``` swift
func importContent(_ content: Subject.Import) -> EventLoopFuture<Subject>
```

#### Parameters

  - content: The content to import

### importContent(in:​peerWise:​user:​)

Import a set of `TaskPeerWise` task into an existing subject

``` swift
func importContent(in subject: Subject, peerWise: [TaskPeerWise], user: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - subject: The subject to import into
  - peerWise: The tasks to import
  - user: The user making the request

### tasksWith(subjectID:​)

Returns all tasks connected to a subject

``` swift
func tasksWith(subjectID: Subject.ID) -> EventLoopFuture<[GenericTask]>
```

#### Parameters

  - subjectID: The id of the subject

### tasksWith(subjectID:​user:​query:​maxAmount:​withSoftDeleted:​)

Returns a set of tasks in a given subject with a filter

``` swift
func tasksWith(subjectID: Subject.ID, user: User, query: TaskOverviewQuery?, maxAmount: Int?, withSoftDeleted: Bool) -> EventLoopFuture<[CreatorTaskContent]>
```

#### Parameters

  - subjectID: The id of the subject
  - user: The user making the request
  - query: The optional query
  - maxAmount: The max amount of tasks
  - withSoftDeleted: If it should return tombstoned data

### feideSubjects(for:​)

``` swift
func feideSubjects(for userID: User.ID) -> EventLoopFuture<[User.FeideSubject]>
```

### save(subjects:​for:​)

``` swift
func save(subjects: [Feide.Subject], for userID: User.ID) -> EventLoopFuture<Void>
```

### update(potensialSubjects:​for:​)

Updates the different potensial relevant subjects and mark them as active if wanted

``` swift
func update(potensialSubjects: [User.FeideSubject.Update], for userID: User.ID) -> EventLoopFuture<Void>
```

#### Parameters

  - potensialSubjects: If the different subjects should be marked as active
  - userID: The user's id
