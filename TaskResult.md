# Extensions on TaskResult

## Properties

### `daysUntilRevisit`

``` swift
public var daysUntilRevisit: Int? 
```

### `content`

``` swift
public var content: TaskResultContent 
```

## Methods

### `create(task:sessionID:user:score:on:)`

Creates a `TaskResult`for testing

``` swift
public static func create(task: TaskDatabaseModel, sessionID: TaskSession.IDValue, user: User, score: Double = 1, on database: Database) throws -> TaskResult 
```

#### Parameters

  - task: The task to create the result for
  - sessionID: The session ID the result is associated with
  - user: The user the result is associated with
  - score: The score fo the result
  - conn: The database connection

#### Throws

If the database query fails

#### Returns

A `TaskResult`
