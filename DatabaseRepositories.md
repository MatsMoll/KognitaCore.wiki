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
var subjectRepository: SubjectRepositoring
```

### `topicRepository`

``` swift
var topicRepository: TopicRepository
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

### `taskResultRepository`

``` swift
var taskResultRepository: TaskResultRepositoring
```

### `lectureNoteRepository`

``` swift
var lectureNoteRepository: LectureNoteRepository
```

### `lectureNoteTakingRepository`

``` swift
var lectureNoteTakingRepository: LectureNoteTakingSessionRepository
```

### `lectureNoteRecapRepository`

``` swift
var lectureNoteRecapRepository: LectureNoteRecapSessionRepository
```

### `examRepository`

``` swift
var examRepository: ExamRepository
```

### `examSessionRepository`

``` swift
var examSessionRepository: ExamSessionRepository
```

### `resourceRepository`

``` swift
var resourceRepository: ResourceRepository
```

### `termRepository`

``` swift
var termRepository: TermRepository
```
