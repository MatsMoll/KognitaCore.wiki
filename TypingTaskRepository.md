# TypingTaskRepository

The functionality needed to handle typing tasks

``` swift
public protocol TypingTaskRepository: DeleteModelRepository 
```

## Inheritance

[`DeleteModelRepository`](./DeleteModelRepository)

## Requirements

### create(from:​by:​)

Create a typing task

``` swift
func create(from content: TypingTask.Create.Data, by user: User?) throws -> EventLoopFuture<TypingTask.Create.Response>
```

#### Parameters

  - content: The data defining the typing task
  - user: The user creating the task

### updateModelWith(id:​to:​by:​)

Updated the typing task

``` swift
func updateModelWith(id: Int, to data: TypingTask.Update.Data, by user: User) throws -> EventLoopFuture<TypingTask.Update.Response>
```

#### Parameters

  - id: The id of the task to update
  - data: The updated task information
  - user: The user updating the task

### importTask(from:​in:​examID:​resourceMap:​)

Imports some task content

``` swift
func importTask(from task: TypingTask.Import, in subtopic: Subtopic, examID: Exam.ID?, resourceMap: [Resource.ID: Resource.ID]) throws -> EventLoopFuture<Void>
```

#### Parameters

  - task: The task information to import
  - subtopic: The subtopic the task is assosiated with
  - examID: The exam the task is assosiated with

### modifyContent(forID:​)

Returns the information needed to display a GUI edit screen for a given task id

``` swift
func modifyContent(forID taskID: Task.ID) throws -> EventLoopFuture<TypingTask.ModifyContent>
```

#### Parameters

  - taskID: The task id to get the information for

### createAnswer(for:​withTextSubmittion:​)

Creates an answer for a given task

``` swift
func createAnswer(for task: TypingTask.ID, withTextSubmittion submit: String) -> EventLoopFuture<TaskAnswer>
```

#### Parameters

  - task: The task id to create the answer for
  - submit: The submitted answer

### typingTaskAnswer(in:​taskID:​)

Returns an answer assoisated with a session and task if it exists

``` swift
func typingTaskAnswer(in sessionID: Sessions.ID, taskID: Task.ID) -> EventLoopFuture<TypingTask.Answer?>
```

#### Parameters

  - sessionID: The session id the answer is assosiated with
  - taskID: The task id the asnwer is assosiated with

### forceDelete(taskID:​by:​)

Permanently delete the task

``` swift
func forceDelete(taskID: Task.ID, by user: User) -> EventLoopFuture<Void>
```

#### Parameters

  - taskID: The task id to delete
  - user: The user deleteing the task

### allTaskAnswers(for:​)

Returns all the answers submitted for a given subject id

``` swift
func allTaskAnswers(for subjectID: Subject.ID) -> EventLoopFuture<[TypingTask.AnswerResult]>
```

#### Parameters

  - subjectID: The id of the subject
