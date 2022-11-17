# MultipleChoiseTaskRepository

The functionality needed for handeling multiple choice tasks

``` swift
public protocol MultipleChoiseTaskRepository: DeleteModelRepository 
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### create(from:​by:​)

Creates a multiple choice task

``` swift
func create(from content: MultipleChoiceTask.Create.Data, by user: User?) throws -> EventLoopFuture<MultipleChoiceTask.Create.Response>
```

#### Parameters

  - content: The content assosiated with the task
  - user: The user creating the task

### updateModelWith(id:​to:​by:​)

Updates a task

``` swift
func updateModelWith(id: Int, to data: MultipleChoiceTask.Update.Data, by user: User) throws -> EventLoopFuture<MultipleChoiceTask.Update.Response>
```

#### Parameters

  - id: The id of the task to update
  - data: The data to update the task to
  - user: The user updating the task

### task(withID:​)

The task for a given id

``` swift
func task(withID taskID: Task.ID) throws -> EventLoopFuture<MultipleChoiceTask>
```

#### Parameters

  - taskID: The id of the task

### modifyContent(forID:​)

The data needed to present a GUI that modifies a task

``` swift
func modifyContent(forID taskID: Task.ID) throws -> EventLoopFuture<MultipleChoiceTask.ModifyContent>
```

#### Parameters

  - taskID: The id of the task to retrive

### create(answer:​sessionID:​)

Creates an given answer that is assosiated with a session

``` swift
func create(answer submit: MultipleChoiceTask.Submit, sessionID: TestSession.ID) -> EventLoopFuture<[TaskAnswer]>
```

#### Parameters

  - submit: The answer that was submitted
  - sessionID: The session the answer was submitted in

### evaluate(\_:​for:​)

Evaluate the score for some selected choices in a task

``` swift
func evaluate(_ choises: [MultipleChoiceTaskChoice.ID], for taskID: MultipleChoiceTask.ID) throws -> EventLoopFuture<TaskSessionResult<[MultipleChoiceTaskChoice.Result]>>
```

#### Parameters

  - choises: The selected choicies
  - taskID: The id of the task

### importTask(from:​in:​examID:​resourceMap:​)

Imports a task

``` swift
func importTask(from taskContent: MultipleChoiceTask.Import, in subtopic: Subtopic, examID: Exam.ID?, resourceMap: [Resource.ID: Resource.ID]) throws -> EventLoopFuture<Void>
```

#### Parameters

  - taskContent: The content defining the task
  - subtopic: The subtopic to import the task in
  - examID: The exam id to assosiate the task with
  - resourceMap: A dict prev resource.id's used in the import to the saved resouces

### createAnswer(choiseID:​sessionID:​)

Creates an answer for a given choice in a session

``` swift
func createAnswer(choiseID: MultipleChoiceTaskChoice.ID, sessionID: TestSession.ID) -> EventLoopFuture<TaskAnswer>
```

#### Parameters

  - choiseID: The id assosiated with the choice
  - sessionID: The id assosiated with the session

### choisesFor(taskID:​)

The different choices in a given task

``` swift
func choisesFor(taskID: MultipleChoiceTask.ID) -> EventLoopFuture<[MultipleChoiceTaskChoice]>
```

#### Parameters

  - taskID: The id assosiated with the given task

### correctChoisesFor(taskID:​)

The correct choices for a given task

``` swift
func correctChoisesFor(taskID: Task.ID) -> EventLoopFuture<[MultipleChoiceTaskChoice]>
```

#### Parameters

  - taskID: The id assosiated with the given task

### evaluate(\_:​agenst:​)

Evaluates some selected choices together with the correct choices

``` swift
func evaluate(_ choises: [MultipleChoiceTaskChoice.ID], agenst correctChoises: [MultipleChoiceTaskChoice]) throws -> TaskSessionResult<[MultipleChoiceTaskChoice.Result]>
```

#### Parameters

  - choises: The selected choices
  - correctChoises: The correct choices

### multipleChoiseAnswers(in:​taskID:​)

The sumbitted answers for a given session and task

``` swift
func multipleChoiseAnswers(in sessionID: Sessions.ID, taskID: Task.ID) -> EventLoopFuture<[MultipleChoiceTaskChoice.Answered]>
```

#### Parameters

  - sessionID: The id assosiated with the sesison to fetch the data for
  - taskID: The id assosiated with the task to fetch the data for

### forceDelete(taskID:​by:​)

Delete the task permanently

``` swift
func forceDelete(taskID: Task.ID, by user: User) -> EventLoopFuture<Void>
```

#### Parameters

  - taskID: The id of the task to delete
  - user: The user deleting the task
