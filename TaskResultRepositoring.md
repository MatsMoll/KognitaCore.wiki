# TaskResultRepositoring

The functionality needed to handle task results

``` swift
public protocol TaskResultRepositoring 
```

## Requirements

### getResults()

Returns all the results for each user

``` swift
func getResults() -> EventLoopFuture<[UserResultOverview]>
```

### getAllResults(for:​)

Returns all the reulst for a given user

``` swift
func getAllResults(for userId: User.ID) -> EventLoopFuture<[TaskResult]>
```

#### Parameters

  - userId: The user to get the results for

### getUserLevel(for:​in:​)

Returns the user level for a user

``` swift
func getUserLevel(for userId: User.ID, in topics: [Topic.ID]) -> EventLoopFuture<[Topic.UserLevel]>
```

#### Parameters

  - userId: The user id of the user to fetch the results for
  - topics: The topics to fetch the level for

### getUserLevel(in:​userId:​)

Returns the users level in a given subject

``` swift
func getUserLevel(in subject: Subject, userId: User.ID) -> EventLoopFuture<User.SubjectLevel>
```

#### Parameters

  - subject: The subject to fetch the user level for
  - userId: The user to fetch the results for

### getSpaceRepetitionTask(for:​sessionID:​)

Get the most relevent tasks according to spaced repetition

``` swift
func getSpaceRepetitionTask(for userID: User.ID, sessionID: PracticeSession.ID) -> EventLoopFuture<SpaceRepetitionTask?>
```

#### Parameters

  - userID: The user to calculate for
  - sessionID: The session to fetch the task for

### createResult(from:​userID:​with:​)

Create a result

``` swift
func createResult(from result: TaskSubmitResultRepresentable, userID: User.ID, with sessionID: Sessions.ID?) -> EventLoopFuture<TaskResult>
```

#### Parameters

  - result: The result to save
  - userID: The user to save the results for
  - sessionID: The session the user performed the result

### updateResult(with:​userID:​with:​)

Update a result

``` swift
func updateResult(with result: TaskSubmitResultRepresentable, userID: User.ID, with sessionID: Sessions.ID?) -> EventLoopFuture<UpdateResultOutcom>
```

#### Parameters

  - result: The result to update it to
  - userID: The id of the user updating the result
  - sessionID: The session the results are related to

### getLastResult(for:​by:​)

Returns the last result for a given task an user

``` swift
func getLastResult(for taskID: Task.ID, by userId: User.ID) -> EventLoopFuture<TaskResult?>
```

#### Parameters

  - taskID: The task to fetch the last result for
  - userId: The user to fetch the result for

### getResult(for:​by:​sessionID:​)

Get a result for a given task, user and session

``` swift
func getResult(for taskID: Task.ID, by userID: User.ID, sessionID: Sessions.ID) -> EventLoopFuture<TaskResult?>
```

#### Parameters

  - taskID: The task id to fetch the result for
  - userID: The user id to fetch the result for
  - sessionID: The session id to getch the result for

### getAmountHistory(for:​in:​numberOfWeeks:​)

Get the amount of activities for a given user and subject

``` swift
func getAmountHistory(for user: User, in subjectId: Subject.ID, numberOfWeeks: Int) -> EventLoopFuture<[TaskResult.History]>
```

#### Parameters

  - user: The user to fetch the history for
  - subjectId: The subject to fetch the history in
  - numberOfWeeks: The number of weeks to fetch

### getAmountHistory(for:​numberOfWeeks:​)

Get the amoutn of activity

``` swift
func getAmountHistory(for user: User, numberOfWeeks: Int) -> EventLoopFuture<[TaskResult.History]>
```

#### Parameters

  - user: The user to fetch the history for
  - numberOfWeeks: The number of weeks to fetch

### recommendedRecap(for:​upperBoundDays:​lowerBoundDays:​limit:​)

Calculat the what topic to recommend a recap

``` swift
func recommendedRecap(for user: User.ID, upperBoundDays: Int, lowerBoundDays: Int, limit: Int) -> EventLoopFuture<[RecommendedRecap]>
```

#### Parameters

  - user: The user to fetch the recommendation for
  - upperBoundDays: The maximum number of days the recommendation is recommended to be recaped on
  - lowerBoundDays: The minimum number of days the recommendation is recommended to be recaped on
  - limit: The maximum amount of recommendations to return

### completionInExamWith(ids:​userID:​)

The results in a exam

``` swift
func completionInExamWith(ids: [Exam.ID], userID: User.ID) -> EventLoopFuture<[Exam.Completion]>
```

#### Parameters

  - ids: The ids of the exam to fetch
  - userID: The user to fetch the results for

### numberOfCompletedTasks()

The total number of tasks completed by all users

``` swift
func numberOfCompletedTasks() -> EventLoopFuture<Int>
```
