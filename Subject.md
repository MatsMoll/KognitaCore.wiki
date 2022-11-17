# Extensions on Subject

## Methods

### `create(name:category:creator:on:)`

``` swift
public static func create(name: String = "Math", category: String = "Tech", creator: User? = nil, on app: Application) throws -> Subject 
```

### `uniqueCode()`

``` swift
public static func uniqueCode() -> String 
```

### `create(name:category:description:creatorId:on:)`

``` swift
public static func create(name: String = "Math", category: String = "Tech", description: String = "Some description", creatorId: User.ID, on database: Database) throws -> Subject 
```

### `makeActive(for:canPractice:on:)`

``` swift
public func makeActive(for user: User, canPractice: Bool, on app: Application) throws 
```

### `makeInactive(for:on:)`

``` swift
public func makeInactive(for user: User, on app: Application) throws 
```

### `grantModeratorPrivilege(for:by:on:)`

``` swift
public func grantModeratorPrivilege(for userID: User.ID, by moderator: User, on app: Application) throws 
```
