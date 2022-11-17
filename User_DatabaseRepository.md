# User.DatabaseRepository

A `UserRepository` that uses a database implementation

``` swift
public struct DatabaseRepository: DatabaseConnectableRepository 
```

## Inheritance

[`DatabaseConnectableRepository`](./DatabaseConnectableRepository), [`ResetPasswordRepositoring`](./ResetPasswordRepositoring), [`UserRepository`](./UserRepository)

## Initializers

### `init(database:password:)`

``` swift
public init(database: Database, password: PasswordHasher) 
```

## Properties

### `database`

The database to connect to

``` swift
public let database: Database
```

## Methods

### `startReset(for:)`

``` swift
public func startReset(for user: User) throws -> EventLoopFuture<User.ResetPassword.Token.Create.Response> 
```

### `reset(to:with:)`

``` swift
public func reset(to content: User.ResetPassword.Data, with token: String) throws -> EventLoopFuture<Void> 
```

### `verify(email:with:)`

``` swift
public func verify(email: String, with password: String) -> EventLoopFuture<User?> 
```

### `user(with:)`

``` swift
public func user(with token: String) -> EventLoopFuture<User?> 
```

### `find(_:)`

``` swift
public func find(_ id: Int) -> EventLoopFuture<User?> 
```

### `find(_:or:)`

``` swift
public func find(_ id: Int, or error: Error) -> EventLoopFuture<User> 
```

### `login(with:)`

``` swift
public func login(with user: User) throws -> EventLoopFuture<User.Login.Token> 
```

### `loginWith(feide:for:)`

``` swift
public func loginWith(feide tokenConfig: TokenConfig, for userID: User.ID) throws -> EventLoopFuture<User.Login.Token> 
```

### `logLogin(for:with:)`

``` swift
public func logLogin(for user: User, with ipAddress: String?) -> EventLoopFuture<Void> 
```

### `create(from:)`

``` swift
public func create(from content: User.Create.Data) throws -> EventLoopFuture<User> 
```

### `unsafeCreate(_:handleDuplicateSilently:)`

``` swift
public func unsafeCreate(_ user: UserRepresentable, handleDuplicateSilently: Bool) throws -> EventLoopFuture<User> 
```

### `first(with:)`

``` swift
public func first(with email: String) -> EventLoopFuture<User?> 
```

### `isModerator(user:subjectID:)`

``` swift
public func isModerator(user: User, subjectID: Subject.ID) -> EventLoopFuture<Bool> 
```

### `isModerator(user:subtopicID:)`

``` swift
public func isModerator(user: User, subtopicID: Subtopic.ID) throws -> EventLoopFuture<Bool> 
```

### `isModerator(user:taskID:)`

``` swift
public func isModerator(user: User, taskID: Task.ID) -> EventLoopFuture<Bool> 
```

### `isModerator(user:topicID:)`

``` swift
public func isModerator(user: User, topicID: Topic.ID) throws -> EventLoopFuture<Bool> 
```

### `canPractice(user:subjectID:)`

``` swift
public func canPractice(user: User, subjectID: Subject.ID) -> EventLoopFuture<Bool> 
```

### `verify(user:with:)`

``` swift
public func verify(user: User, with token: User.VerifyEmail.Token) -> EventLoopFuture<Void> 
```

### `verifyToken(for:)`

``` swift
public func verifyToken(for userID: User.ID) -> EventLoopFuture<User.VerifyEmail.Token> 
```

### `saveFeide(grant:for:)`

``` swift
public func saveFeide(grant: Feide.Grant, for userID: User.ID) -> EventLoopFuture<Void> 
```

### `latestFeideGrant(for:)`

``` swift
public func latestFeideGrant(for userID: User.ID) -> EventLoopFuture<Feide.Grant?> 
```

### `markAsOutdated(grant:for:)`

``` swift
public func markAsOutdated(grant: Feide.Grant, for userID: User.ID) -> EventLoopFuture<Void> 
```

### `latestFeideToken(for:)`

``` swift
public func latestFeideToken(for userID: User.ID) -> EventLoopFuture<User.Login.Token?> 
```

### `numberOfUsers()`

``` swift
public func numberOfUsers() -> EventLoopFuture<Int> 
```
