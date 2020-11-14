# TaskResultRepositoring

``` swift
public protocol TaskResultRepositoring
```

## Requirements

### getResults()

``` swift
func getResults() -> EventLoopFuture<[UserResultOverview]>
```

### getAllResults(for:​)

``` swift
func getAllResults(for userId: User.ID) -> EventLoopFuture<[TaskResult]>
```

### getUserLevel(for:​in:​)

``` swift
func getUserLevel(for userId: User.ID, in topics: [Topic.ID]) -> EventLoopFuture<[Topic.UserLevel]>
```

### getUserLevel(in:​userId:​)

``` swift
func getUserLevel(in subject: Subject, userId: User.ID) -> EventLoopFuture<User.SubjectLevel>
```

### getSpaceRepetitionTask(for:​sessionID:​)

``` swift
func getSpaceRepetitionTask(for userID: User.ID, sessionID: PracticeSession.ID) -> EventLoopFuture<SpaceRepetitionTask?>
```

### createResult(from:​userID:​with:​)

``` swift
func createResult(from result: TaskSubmitResultRepresentable, userID: User.ID, with sessionID: Sessions.ID?) -> EventLoopFuture<TaskResult>
```

### updateResult(with:​userID:​with:​)

``` swift
func updateResult(with result: TaskSubmitResultRepresentable, userID: User.ID, with sessionID: Sessions.ID?) -> EventLoopFuture<UpdateResultOutcom>
```

### getLastResult(for:​by:​)

``` swift
func getLastResult(for taskID: Task.ID, by userId: User.ID) -> EventLoopFuture<TaskResult?>
```

### getResult(for:​by:​sessionID:​)

``` swift
func getResult(for taskID: Task.ID, by userID: User.ID, sessionID: Int) -> EventLoopFuture<TaskResult?>
```

### getAmountHistory(for:​in:​numberOfWeeks:​)

``` swift
func getAmountHistory(for user: User, in subjectId: Subject.ID, numberOfWeeks: Int) -> EventLoopFuture<[TaskResult.History]>
```

### getAmountHistory(for:​numberOfWeeks:​)

``` swift
func getAmountHistory(for user: User, numberOfWeeks: Int) -> EventLoopFuture<[TaskResult.History]>
```

### recommendedRecap(for:​upperBoundDays:​lowerBoundDays:​limit:​)

``` swift
func recommendedRecap(for user: User.ID, upperBoundDays: Int, lowerBoundDays: Int, limit: Int) -> EventLoopFuture<[RecommendedRecap]>
```

### completionInExamWith(ids:​userID:​)

``` swift
func completionInExamWith(ids: [Exam.ID], userID: User.ID) -> EventLoopFuture<[Exam.Completion]>
```
