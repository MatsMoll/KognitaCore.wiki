# SubjectTestRepositoring

The functionality needed for handeling subject tests

``` swift
public protocol SubjectTestRepositoring: DeleteModelRepository 
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### find(\_:​or:​)

Finds a subject test

``` swift
func find(_ id: SubjectTest.ID, or error: Error) -> EventLoopFuture<SubjectTest>
```

#### Parameters

  - id: The id of the subject test
  - error: The error to throw if the id do not exist

### create(from:​by:​)

Creates a subject test

``` swift
func create(from content: SubjectTest.Create.Data, by user: User?) throws -> EventLoopFuture<SubjectTest.Create.Response>
```

#### Parameters

  - content: The data defining the subject test
  - user: The user creating the test

### updateModelWith(id:​to:​by:​)

``` swift
func updateModelWith(id: Int, to data: SubjectTest.Update.Data, by user: User) throws -> EventLoopFuture<SubjectTest.Update.Response>
```

### open(test:​by:​)

Opens a test so users can enter

``` swift
func open(test: SubjectTest, by user: User) throws -> EventLoopFuture<SubjectTest>
```

#### Parameters

  - test: The test to open
  - user: The user that opens the test
  - conn: The database connection

#### Returns

A future that contains the opend test

### enter(test:​with:​by:​)

A user enters a test in order to submit answers etc

``` swift
func enter(test: SubjectTest, with request: SubjectTest.Enter.Request, by user: User) -> EventLoopFuture<TestSession>
```

#### Parameters

  - test: The test to enter
  - request: The needed metadata to enter the test
  - user: The user that enters the test
  - conn: The database connection

#### Returns

A `TestSession` for the user

### userCompletionStatus(in:​user:​)

Retrive data about the test

``` swift
func userCompletionStatus(in test: SubjectTest, user: User) throws -> EventLoopFuture<SubjectTest.CompletionStatus>
```

#### Parameters

  - test: The test to get the status for
  - user: The user requesting the data
  - conn: The database connection

#### Returns

A `SubjectTest.CompletionStatus` for a test

### taskWith(id:​in:​for:​)

Fetches the task and it's metadata

``` swift
func taskWith(id: Int, in session: TestSessionRepresentable, for user: User) throws -> EventLoopFuture<SubjectTest.MultipleChoiseTaskContent>
```

#### Parameters

  - id: The id of the task to fetch
  - session: The test session
  - user: The user to fetch the data for
  - conn: The database connection

#### Returns

The data needed to present a task

### results(for:​user:​)

Fetches the general results on a test

``` swift
func results(for test: SubjectTest, user: User) throws -> EventLoopFuture<SubjectTest.Results>
```

#### Parameters

  - test: The test to fetch the data for
  - user: The user requesting the data
  - conn: The database connection

#### Returns

The results of the test

### currentlyOpenTest(for:​)

Returns the tests that a user can enter in

``` swift
func currentlyOpenTest(for user: User) throws -> EventLoopFuture<SubjectTest.UserOverview?>
```

#### Parameters

  - user: The user to find the tests for
  - conn: The database connection

### all(in:​for:​)

Returns a list of all the different tests in a subject

``` swift
func all(in subject: Subject, for user: User) throws -> EventLoopFuture<[SubjectTest]>
```

#### Parameters

  - subject: The subject the tests is for
  - user: The user that requests the tests
  - conn: The database connectino

### taskIDsFor(testID:​)

Returns a test response for a given id

``` swift
func taskIDsFor(testID id: SubjectTest.ID) throws -> EventLoopFuture<[Task.ID]>
```

#### Parameters

  - id: The id of the test
  - user: The user requestiong the test
  - conn: The database connection

### firstTaskID(testID:​)

The first task id for the test

``` swift
func firstTaskID(testID: SubjectTest.ID) throws -> EventLoopFuture<Int?>
```

#### Parameters

  - testID: The id assosiated with the test

### end(test:​by:​)

Ends the `SubjectTest`

``` swift
func end(test: SubjectTest, by user: User) throws -> EventLoopFuture<Void>
```

#### Parameters

  - test: The test to end
  - user: The user ending the test

### scoreHistogram(for:​user:​)

Returns the histogram data for the differnet scores in a test

``` swift
func scoreHistogram(for test: SubjectTest, user: User) throws -> EventLoopFuture<SubjectTest.ScoreHistogram>
```

#### Parameters

  - test: The test to return the data for
  - user: The user requesting the data

### currentlyOpenTest(in:​user:​)

Returns a open test in a subject

``` swift
func currentlyOpenTest(in subject: Subject, user: User) throws -> EventLoopFuture<SubjectTest.UserOverview?>
```

#### Parameters

  - subject: The subject to get retrive the tests for
  - user: The user requesting the data

### isOpen(testID:​)

Checks if a test is open

``` swift
func isOpen(testID: SubjectTest.ID) -> EventLoopFuture<Bool>
```

#### Parameters

  - testID: The id assosiated with the test

### detailedUserResults(for:​maxScore:​user:​)

Returns a detailed result of all the users in a test

``` swift
func detailedUserResults(for test: SubjectTest, maxScore: Double, user: User) throws -> EventLoopFuture<[SubjectTest.UserResult]>
```

#### Parameters

  - test: The test to return the data for
  - maxScore: The maximum score in the test
  - user: The user re question the test

### stats(for:​)

Returns some stats for the differnet tests in a subject

``` swift
func stats(for subject: Subject) throws -> EventLoopFuture<[SubjectTest.DetailedResult]>
```

#### Parameters

  - subject: The subject to return the stats for
