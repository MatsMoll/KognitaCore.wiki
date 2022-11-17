# RepositoriesRepresentable

A protocol defining all the different repositories needed to run the service

``` swift
public protocol RepositoriesRepresentable 
```

## Requirements

### topicRepository

A topic repository

``` swift
var topicRepository: TopicRepository 
```

### subjectRepository

A subject repository

``` swift
var subjectRepository: SubjectRepositoring 
```

### subjectTestRepository

A repository handeling subject tests

``` swift
var subjectTestRepository: SubjectTestRepositoring 
```

### userRepository

A repository handeling users

``` swift
var userRepository: UserRepository 
```

### subtopicRepository

A repository handeling subtopics

``` swift
var subtopicRepository: SubtopicRepositoring 
```

### testSessionRepository

A repository handeling test sessions

``` swift
var testSessionRepository: TestSessionRepositoring 
```

### practiceSessionRepository

A repository handeling practice session

``` swift
var practiceSessionRepository: PracticeSessionRepository 
```

### multipleChoiceTaskRepository

A repository handleing mutliple choice tasks

``` swift
var multipleChoiceTaskRepository: MultipleChoiseTaskRepository 
```

### typingTaskRepository

A repository handleing typing tasks

``` swift
var typingTaskRepository: TypingTaskRepository 
```

### taskSolutionRepository

A repository handleing task solutions

``` swift
var taskSolutionRepository: TaskSolutionRepositoring 
```

### taskDiscussionRepository

A repository handleing task discussions

``` swift
var taskDiscussionRepository: TaskDiscussionRepositoring 
```

### taskResultRepository

A repository handling task results

``` swift
var taskResultRepository: TaskResultRepositoring 
```

### lectureNoteRepository

A repository handeling lecture notes

``` swift
var lectureNoteRepository: LectureNoteRepository 
```

### lectureNoteTakingRepository

A repository handeling note taking

``` swift
var lectureNoteTakingRepository: LectureNoteTakingSessionRepository 
```

### lectureNoteRecapRepository

A repository handeling lecture note recap sessions

``` swift
var lectureNoteRecapRepository: LectureNoteRecapSessionRepository 
```

### examRepository

A repository handeling exams

``` swift
var examRepository: ExamRepository 
```

### examSessionRepository

A repository handeling exam sessions

``` swift
var examSessionRepository: ExamSessionRepository 
```

### resourceRepository

A repository handeling resources

``` swift
var resourceRepository: ResourceRepository 
```

### termRepository

A repository handeling terms

``` swift
var termRepository: TermRepository 
```
