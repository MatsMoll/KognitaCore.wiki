# ExamRepository

The functionality for a repository handeling exams

``` swift
public protocol ExamRepository 
```

## Requirements

### find(id:​)

Finds an Exam

``` swift
func find(id: Exam.ID) -> EventLoopFuture<Exam>
```

#### Parameters

  - id: The id of the exam

### findExamWith(subjectID:​year:​type:​)

Fines an exam if it exists within a subject, year and type

``` swift
func findExamWith(subjectID: Subject.ID, year: Int, type: ExamType) -> EventLoopFuture<Exam?>
```

#### Parameters

  - subjectID: The subject id
  - year: The year of an exam
  - type: The type of exam

### create(from:​)

Creates an exam

``` swift
func create(from content: Exam.Create.Data) -> EventLoopFuture<Exam>
```

#### Parameters

  - content: The data defining the exam

### update(id:​to:​)

Updates an exam

``` swift
func update(id: Exam.ID, to content: Exam.Create.Data) -> EventLoopFuture<Exam>
```

#### Parameters

  - id: The id of the exam to update
  - content: The content to update the exam to

### delete(id:​)

Delete an exam

``` swift
func delete(id: Exam.ID) -> EventLoopFuture<Void>
```

#### Parameters

  - id: The exam to delete

### allExamsWith(subjectID:​)

Returns all exams with in a subject

``` swift
func allExamsWith(subjectID: Subject.ID) -> EventLoopFuture<[Exam]>
```

#### Parameters

  - subjectID: The subject id

### allExamsWithNumberOfTasksFor(subjectID:​userID:​)

Returns all the exams in a subject, but also with the number of tasks the exam contains

``` swift
func allExamsWithNumberOfTasksFor(subjectID: Subject.ID, userID: User.ID?) -> EventLoopFuture<[Exam.WithCompletion]>
```

#### Parameters

  - subjectID: The subject id
  - userID: The id of the user that requests the information
