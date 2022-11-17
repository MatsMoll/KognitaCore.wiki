# TestableRepositories

``` swift
public class TestableRepositories: RepositoriesRepresentable 
```

## Inheritance

[`RepositoriesRepresentable`](./RepositoriesRepresentable)

## Properties

### `examRepository`

``` swift
public var examRepository: ExamRepository
```

### `examSessionRepository`

``` swift
public var examSessionRepository: ExamSessionRepository
```

### `lectureNoteRepository`

``` swift
public var lectureNoteRepository: LectureNoteRepository
```

### `taskResultRepository`

``` swift
public var taskResultRepository: TaskResultRepositoring
```

### `topicRepository`

``` swift
public var topicRepository: TopicRepository
```

### `subjectRepository`

``` swift
public var subjectRepository: SubjectRepositoring
```

### `subjectTestRepository`

``` swift
public var subjectTestRepository: SubjectTestRepositoring
```

### `userRepository`

``` swift
public var userRepository: UserRepository
```

### `subtopicRepository`

``` swift
public var subtopicRepository: SubtopicRepositoring
```

### `testSessionRepository`

``` swift
public var testSessionRepository: TestSessionRepositoring
```

### `practiceSessionRepository`

``` swift
public var practiceSessionRepository: PracticeSessionRepository
```

### `multipleChoiceTaskRepository`

``` swift
public var multipleChoiceTaskRepository: MultipleChoiseTaskRepository
```

### `typingTaskRepository`

``` swift
public var typingTaskRepository: TypingTaskRepository
```

### `taskSolutionRepository`

``` swift
public var taskSolutionRepository: TaskSolutionRepositoring
```

### `taskDiscussionRepository`

``` swift
public var taskDiscussionRepository: TaskDiscussionRepositoring
```

### `lectureNoteRecapRepository`

``` swift
public var lectureNoteRecapRepository: LectureNoteRecapSessionRepository
```

### `lectureNoteTakingRepository`

``` swift
public var lectureNoteTakingRepository: LectureNoteTakingSessionRepository
```

### `resourceRepository`

``` swift
public var resourceRepository: ResourceRepository
```

### `termRepository`

``` swift
public var termRepository: TermRepository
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
