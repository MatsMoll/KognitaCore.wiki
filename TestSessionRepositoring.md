# TestSessionRepositoring

``` swift
public protocol TestSessionRepositoring 
```

## Requirements

### submit(content:​sessionID:​by:​)

Submits a answer to a task

``` swift
func submit(content: MultipleChoiceTask.Submit, sessionID: TestSession.ID, by user: User) -> EventLoopFuture<Void>
```

#### Parameters

  - content: The metadata needed to submit a answer
  - session: The session to submit the answer to
  - user: The user that is submitting the answer
  - conn: The database conenction

### submit(testID:​by:​)

Submits a test session to be evaluated

``` swift
func submit(testID: TestSession.ID, by user: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - test: The session to submit
  - user: The user submitting the session
  - conn: The database connection

### results(in:​for:​)

Fetches the results in a test for a given user

``` swift
func results(in test: TestSession.ID, for user: User) -> EventLoopFuture<KognitaModels.TestSession.Results>
```

#### Parameters

  - test: The test to fetch the results from
  - user: The user to fetch the result for
  - conn: The database connection

#### Returns

The results from a session

### overview(in:​for:​)

Returns an overview over a test session

``` swift
func overview(in session: TestSessionRepresentable, for user: User) throws -> EventLoopFuture<TestSession.PreSubmitOverview>
```

#### Parameters

  - test: The session to get a overview over
  - user: The user requesting the overview
  - conn: The database connection

### getSessions(for:​)

``` swift
func getSessions(for user: User) -> EventLoopFuture<[TestSession.CompletedOverview]>
```

### solutions(for:​in:​pivotID:​)

``` swift
func solutions(for user: User, in session: TestSessionRepresentable, pivotID: Int) throws -> EventLoopFuture<[TaskSolution.Response]>
```

### results(in:​pivotID:​)

``` swift
func results(in session: TestSessionRepresentable, pivotID: Int) throws -> EventLoopFuture<TestSession.DetailedTaskResult>
```

### createResult(for:​)

``` swift
func createResult(for session: TestSessionRepresentable) throws -> EventLoopFuture<Void>
```

### testIDFor(id:​)

``` swift
func testIDFor(id: TestSession.ID) -> EventLoopFuture<SubjectTest.ID>
```

### sessionReporesentableWith(id:​)

``` swift
func sessionReporesentableWith(id: TestSession.ID) -> EventLoopFuture<TestSessionRepresentable>
```
