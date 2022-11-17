# Extensions on TaskSolution

## Methods

### `create(creator:task:solution:presentUser:on:)`

``` swift
public static func create(creator: User?   = nil,
                              task: TaskDatabaseModel?   = nil,
                              solution: String  = UUID().uuidString,
                              presentUser: Bool    = true,
                              on app: Application) throws -> TaskSolution 
```

### `create(creatorId:solution:presentUser:taskID:on:)`

``` swift
public static func create(creatorId: User.ID,
                              solution: String,
                              presentUser: Bool,
                              taskID: Task.ID,
                              on database: Database) throws -> TaskSolution 
```
