# DeleteModelRepository

A repository that contains a delete functionality

``` swift
public protocol DeleteModelRepository
```

## Requirements

### deleteModelWith(id:​by:​)

Deletes a model from a repository

``` swift
func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void>
```

#### Parameters

  - id: The id assosiated with the model to delete
  - user: The user requestion the delete
