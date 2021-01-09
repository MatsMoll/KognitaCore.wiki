# TestableRepositories

``` swift
public class TestableRepositories: RepositoriesRepresentable
```

## Inheritance

[`RepositoriesRepresentable`](./RepositoriesRepresentable)

## Properties

### `examRepository`

``` swift
var examRepository: ExamRepository
```

### `examSessionRepository`

``` swift
var examSessionRepository: ExamSessionRepository
```

### `lectureNoteRepository`

``` swift
var lectureNoteRepository: LectureNoteRepository
```

### `taskResultRepository`

``` swift
var taskResultRepository: TaskResultRepositoring
```

### `topicRepository`

``` swift
var topicRepository: TopicRepository
```

### `subjectRepository`

``` swift
var subjectRepository: SubjectRepositoring
```

### `subjectTestRepository`

``` swift
var subjectTestRepository: SubjectTestRepositoring
```

### `userRepository`

``` swift
var userRepository: UserRepository
```

### `subtopicRepository`

``` swift
var subtopicRepository: SubtopicRepositoring
```

### `testSessionRepository`

``` swift
var testSessionRepository: TestSessionRepositoring
```

### `practiceSessionRepository`

``` swift
var practiceSessionRepository: PracticeSessionRepository
```

### `multipleChoiceTaskRepository`

``` swift
var multipleChoiceTaskRepository: MultipleChoiseTaskRepository
```

### `typingTaskRepository`

``` swift
var typingTaskRepository: TypingTaskRepository
```

### `taskSolutionRepository`

``` swift
var taskSolutionRepository: TaskSolutionRepositoring
```

### `taskDiscussionRepository`

``` swift
var taskDiscussionRepository: TaskDiscussionRepositoring
```

### `lectureNoteRecapRepository`

``` swift
var lectureNoteRecapRepository: LectureNoteRecapSessionRepository
```

### `lectureNoteTakingRepository`

``` swift
var lectureNoteTakingRepository: LectureNoteTakingSessionRepository
```

### `resourceRepository`

``` swift
var resourceRepository: ResourceRepository
```

### `termRepository`

``` swift
var termRepository: TermRepository
```

## Methods

### `testable(with:)`

``` swift
public static func testable(with app: Application) -> TestableRepositories
```

### `testable(database:password:)`

``` swift
public static func testable(database: Database, password: PasswordHasher) -> TestableRepositories
```

### `reset()`

``` swift
public static func reset()
```

### `modifyRepositories(_:)`

``` swift
public static func modifyRepositories(_ modifier: @escaping (inout TestableRepositories) -> Void)
```
