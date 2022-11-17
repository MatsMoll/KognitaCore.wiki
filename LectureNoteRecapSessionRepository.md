# LectureNoteRecapSessionRepository

``` swift
public protocol LectureNoteRecapSessionRepository 
```

## Requirements

### create(recap:​for:​)

``` swift
func create(recap: LectureNote.RecapSession.Create.Data, for user: User) -> EventLoopFuture<LectureNote.RecapSession.ID>
```

### currentTaskIndex(sessionID:​)

``` swift
func currentTaskIndex(sessionID: LectureNote.RecapSession.ID) -> EventLoopFuture<Int>
```

### taskWith(index:​sessionID:​)

``` swift
func taskWith(index: Int, sessionID: LectureNote.RecapSession.ID) -> EventLoopFuture<GenericTask>
```

### submit(answer:​forIndex:​userID:​sessionID:​)

``` swift
func submit(answer: LectureNote.RecapSession.Submit, forIndex index: Int, userID: User.ID, sessionID: LectureNote.RecapSession.ID) -> EventLoopFuture<Void>
```

### taskContentFor(index:​sessionID:​userID:​)

``` swift
func taskContentFor(index: Int, sessionID: LectureNote.RecapSession.ID, userID: User.ID) -> EventLoopFuture<LectureNote.RecapSession.ExecuteTask>
```

### taskIDFor(index:​sessionID:​userID:​)

``` swift
func taskIDFor(index: Int, sessionID: LectureNote.RecapSession.ID, userID: User.ID) -> EventLoopFuture<Task.ID>
```

### getResult(for:​)

``` swift
func getResult(for sessionID: LectureNote.RecapSession.ID) -> EventLoopFuture<[Sessions.TaskResult]>
```

### subjectFor(sessionID:​)

``` swift
func subjectFor(sessionID: LectureNote.RecapSession.ID) -> EventLoopFuture<Subject>
```
