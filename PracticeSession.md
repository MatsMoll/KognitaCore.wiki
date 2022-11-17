# Extensions on PracticeSession

## Methods

### `create(in:for:numberOfTaskGoal:on:)`

Creates a `PracticeSession`

``` swift
public static func create(in subtopicIDs: Set<Subtopic.ID>, for user: User, numberOfTaskGoal: Int = 5, on app: Application) throws -> PracticeSessionRepresentable 
```

#### Parameters

  - subtopicIDs: The subtopic ids the session should handle
  - user: The user owning the session
  - numberOfTaskGoal: A set goal for compleating a number of task
  - conn: The database connection

#### Throws

If the database query failes

#### Returns

A `TaskSession.PracticeParameter` representing a session
