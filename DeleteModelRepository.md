# DeleteModelRepository

A repository that contains a delete functionality

``` swift
public protocol DeleteModelRepository 
```

## Default Implementations

### `deleteDatabase(_:modelID:)`

A helper function for database repositories that adds a delete method

``` swift
public func deleteDatabase<DatabaseModel: Model>(_ modelType: DatabaseModel.Type, modelID: Int) -> EventLoopFuture<Void> where DatabaseModel.IDValue == Int 
```

#### Parameters

  - modelType: The database model to delete
  - modelID: The id of the model to delete

#### Returns

Returns a future

## Requirements

### deleteModelWith(id:​by:​)

Deletes a model from a repository

``` swift
func deleteModelWith(id: Int, by user: User?) throws -> EventLoopFuture<Void>
```

#### Parameters

  - id: The id assosiated with the model to delete
  - user: The user requestion the delete
