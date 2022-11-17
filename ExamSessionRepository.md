# ExamSessionRepository

``` swift
public protocol ExamSessionRepository 
```

## Requirements

### create(for:​by:​)

``` swift
func create(for examID: Exam.ID, by user: User) -> EventLoopFuture<ExamSession>
```

### extend(session:​for:​)

``` swift
func extend(session: ExamSession.ID, for user: User) -> EventLoopFuture<Void>
```

### submit(\_:​sessionID:​by:​)

``` swift
func submit(_ submit: MultipleChoiceTask.Submit, sessionID: Exam.ID, by user: User) -> EventLoopFuture<TaskSessionResult<[MultipleChoiceTaskChoice.Result]>>
```

### submit(\_:​sessionID:​by:​)

``` swift
func submit(_ submit: TypingTask.Submit, sessionID: Exam.ID, by user: User) -> EventLoopFuture<Void>
```

### find(\_:​)

``` swift
func find(_ id: Int) -> EventLoopFuture<ExamSession>
```

### subjectFor(sessionID:​)

``` swift
func subjectFor(sessionID: ExamSession.ID) -> EventLoopFuture<Subject>
```

### taskID(index:​in:​)

``` swift
func taskID(index: Int, in sessionID: ExamSession.ID) -> EventLoopFuture<Task.ID>
```

### getResult(for:​)

``` swift
func getResult(for sessionID: ExamSession.ID) -> EventLoopFuture<[Sessions.TaskResult]>
```

### currentActiveTask(in:​)

``` swift
func currentActiveTask(in session: ExamSession.ID) -> EventLoopFuture<TaskType>
```

### taskAt(index:​in:​)

``` swift
func taskAt(index: Int, in sessionID: ExamSession.ID) -> EventLoopFuture<TaskType>
```

### sessionWith(id:​isOwnedBy:​)

``` swift
func sessionWith(id: ExamSession.ID, isOwnedBy userID: User.ID) -> EventLoopFuture<Bool>
```

### goalProgress(in:​)

``` swift
func goalProgress(in sessionID: ExamSession.ID) -> EventLoopFuture<Int>
```
