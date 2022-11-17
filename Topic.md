# Extensions on Topic

## Methods

### `create(name:chapter:creator:subject:on:)`

``` swift
public static func create(name: String = "Topic", chapter: Int = 1, creator: User? = nil, subject: Subject? = nil, on app: Application) throws -> Topic 
```

### `create(name:chapter:subjectId:on:)`

``` swift
public static func create(name: String = "Topic", chapter: Int = 1, subjectId: Subject.ID, on database: Database) throws -> Topic 
```
