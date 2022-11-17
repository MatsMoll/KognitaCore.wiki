# Extensions on Subtopic

## Methods

### `create(name:topic:on:)`

Creates a Subtopic for testing

``` swift
public static func create(name: String = "Topic", topic: Topic? = nil, on app: Application) throws -> Subtopic 
```

#### Parameters

  - name: The name of the subtopic
  - topic: The topic the subtopic is connected to
  - conn: The database connection

#### Throws

If duplicates

#### Returns

The created `Subtopic`

### `create(name:topicId:on:)`

Creates a Subtopic for testing

``` swift
public static func create(name: String = "Topic", topicId: Topic.ID, on database: Database) throws -> Subtopic 
```

#### Parameters

  - name: The name of the subtopic
  - topicId: The id of the topic the subtopic is connected to
  - conn: The database connection

#### Throws

If duplicates

#### Returns

The created `Subtopic`
