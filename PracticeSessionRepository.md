# PracticeSessionRepository

The functionality needed for a practice session repository

``` swift
public protocol PracticeSessionRepository 
```

## Requirements

### create(from:​by:​)

Create a practice session for a given user

``` swift
func create(from content: PracticeSession.Create.Data, by user: User) throws -> EventLoopFuture<PracticeSession.Create.Response>
```

#### Parameters

  - content: The config of the practice session
  - user: The user creating the session

### getSessions(for:​)

Returns all the practice sessions for a given user

``` swift
func getSessions(for user: User) throws -> EventLoopFuture<[PracticeSession.Overview]>
```

#### Parameters

  - user: The user to fetch the session for

### extend(session:​for:​)

Extending the session goal for a given session

``` swift
func extend(session: PracticeSession.ID, for user: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - session: The session to extend
  - user: The user extending the session

### submit(\_:​in:​by:​)

Submitting a answer for a given session

``` swift
func submit(_ submit: MultipleChoiceTask.Submit, in session: PracticeSessionRepresentable, by user: User) throws -> EventLoopFuture<TaskSessionResult<[MultipleChoiceTaskChoice.Result]>>
```

#### Parameters

  - submit: The answer to submit
  - session: The session to submit to
  - user: The user submitting the answer

### submit(\_:​in:​by:​)

Submitting a topic typing task for a session

``` swift
func submit(_ submit: TypingTask.Submit, in session: PracticeSessionRepresentable, by user: User) throws -> EventLoopFuture<TaskSessionResult<TypingTask.Submit>>
```

#### Parameters

  - submit: The answer to submit
  - session: The session to submit to
  - user: The user submitting the answer

### currentActiveTask(in:​)

The current active task for a session

``` swift
func currentActiveTask(in session: PracticeSession) throws -> EventLoopFuture<TaskType>
```

#### Parameters

  - session: The session to find the task for

### end(\_:​for:​)

Ending the session for a given user

``` swift
func end(_ session: PracticeSessionRepresentable, for user: User) -> EventLoopFuture<PracticeSessionRepresentable>
```

#### Parameters

  - session: The session to end
  - user: The user wanting to end the session

### end(sessionID:​for:​)

Ending the session for a given user

``` swift
func end(sessionID: PracticeSession.ID, for user: User) -> EventLoopFuture<Void>
```

#### Parameters

  - sessionID: The session to end
  - user: The user wanting to end the session

### find(\_:​)

Returning the session with a given ID

``` swift
func find(_ id: Int) -> EventLoopFuture<PracticeSessionRepresentable>
```

#### Parameters

  - id: The id assosated with the session

### taskID(index:​in:​)

Returning the task id in a given session and index

``` swift
func taskID(index: Int, in sessionID: PracticeSession.ID) -> EventLoopFuture<Task.ID>
```

#### Parameters

  - index: The task index in the session
  - sessionID: The session id

### tasksWith(sessionID:​)

``` swift
func tasksWith(sessionID: PracticeSession.ID) -> EventLoopFuture<[Task.ID]>
```

### getResult(for:​)

Returnting the results for a session id

``` swift
func getResult(for sessionID: PracticeSession.ID) throws -> EventLoopFuture<[Sessions.TaskResult]>
```

#### Parameters

  - sessionID: The session id

### taskAt(index:​in:​)

Returning the task for a given index in a session id

``` swift
func taskAt(index: Int, in sessionID: PracticeSession.ID) throws -> EventLoopFuture<TaskType>
```

#### Parameters

  - index: The index for in the session
  - sessionID: The sessino id

### sessionWith(id:​isOwnedBy:​)

Checking if the session is owned by a user

``` swift
func sessionWith(id: PracticeSession.ID, isOwnedBy userID: User.ID) -> EventLoopFuture<Bool>
```

#### Parameters

  - id: The session id to check
  - userID: The id of the user

### goalProgress(in:​)

Returning the progress in a session

``` swift
func goalProgress(in sessionID: PracticeSession.ID) -> EventLoopFuture<Int>
```

#### Parameters

  - sessionID: The session to get the progress for
