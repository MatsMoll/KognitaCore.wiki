# DatabaseRepositories

A representation of different database repositories
This will lazely init all the repositories in order to improve performance

``` swift
public struct DatabaseRepositories: RepositoriesRepresentable 
```

## Inheritance

[`RepositoriesRepresentable`](./RepositoriesRepresentable)

## Properties

### `subjectRepository`

``` swift
public var subjectRepository: SubjectRepositoring 
```

### `topicRepository`

``` swift
public var topicRepository: TopicRepository 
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

### `taskResultRepository`

``` swift
public var taskResultRepository: TaskResultRepositoring 
```

### `lectureNoteRepository`

``` swift
public var lectureNoteRepository: LectureNoteRepository 
```

### `lectureNoteTakingRepository`

``` swift
public var lectureNoteTakingRepository: LectureNoteTakingSessionRepository 
```

### `lectureNoteRecapRepository`

``` swift
public var lectureNoteRecapRepository: LectureNoteRecapSessionRepository 
```

### `examRepository`

``` swift
public var examRepository: ExamRepository 
```

### `examSessionRepository`

``` swift
public var examSessionRepository: ExamSessionRepository 
```

### `resourceRepository`

``` swift
public var resourceRepository: ResourceRepository 
```

### `termRepository`

``` swift
public var termRepository: TermRepository 
```
