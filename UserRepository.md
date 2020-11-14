# UserRepository

A protocol defining the needed functionality for a repository handeling a `User`

``` swift
public protocol UserRepository: ResetPasswordRepositoring
```

## Inheritance

[`ResetPasswordRepositoring`](./ResetPasswordRepositoring)

## Requirements

### find(\_:​)

Finds the user given an id

``` swift
func find(_ id: User.ID) -> EventLoopFuture<User?>
```

#### Parameters

  - id: The id of the user

#### Returns

A future user if it exists

### find(\_:​or:​)

Finds the user given an id

``` swift
func find(_ id: User.ID, or error: Error) -> EventLoopFuture<User>
```

#### Parameters

  - id: The id of the user
  - error: An error if the user do not exist

#### Returns

A future user

### create(from:​)

Creates a `User`

``` swift
func create(from content: User.Create.Data) throws -> EventLoopFuture<User>
```

#### Parameters

  - content: The content defining the new user

### login(with:​)

Login using a token based method

``` swift
func login(with user: User) throws -> EventLoopFuture<User.Login.Token>
```

#### Parameters

  - user: The user to login as

#### Returns

A future `User.Login.Token`

### logLogin(for:​with:​)

Logs a user login

``` swift
func logLogin(for user: User, with ipAddress: String?) -> EventLoopFuture<Void>
```

#### Parameters

  - user: The user to log
  - ipAddress: The ip address if it exists

### verify(email:​with:​)

Verify that the password is correct for a given email

``` swift
func verify(email: String, with password: String) -> EventLoopFuture<User?>
```

#### Parameters

  - email: The email assosiated with an `User`
  - password: The password to verify

#### Returns

A future user if the email password combo was correct

### user(with:​)

Returns a user for a fiven login token

``` swift
func user(with token: String) -> EventLoopFuture<User?>
```

#### Parameters

  - token: The token assosiated with the user

#### Returns

A future `User` if correct

### first(with:​)

Returns a user with a given email

``` swift
func first(with email: String) -> EventLoopFuture<User?>
```

#### Parameters

  - email: The email to filter on

### isModerator(user:​subjectID:​)

Checks if a user is a moderator in a subject

``` swift
func isModerator(user: User, subjectID: Subject.ID) -> EventLoopFuture<Bool>
```

#### Parameters

  - user: The user to check
  - subjectID: The subject id

#### Returns

A future `Bool` indicating if the user is a moderator

### isModerator(user:​subtopicID:​)

Checks if a user is a moderator in a subtopic

``` swift
func isModerator(user: User, subtopicID: Subtopic.ID) throws -> EventLoopFuture<Bool>
```

#### Parameters

  - user: The user to check
  - subtopicID: The subtopicid

#### Returns

A future `Bool` indicating if the user is a moderator

### isModerator(user:​taskID:​)

Checks if a user is a moderator in a task

``` swift
func isModerator(user: User, taskID: Task.ID) -> EventLoopFuture<Bool>
```

#### Parameters

  - user: The user to check
  - taskID: The task id

#### Returns

A future `Bool` indicating if the user is a moderator

### isModerator(user:​topicID:​)

Checks if a user is a moderator in a topic id

``` swift
func isModerator(user: User, topicID: Topic.ID) throws -> EventLoopFuture<Bool>
```

#### Parameters

  - user: The user to check
  - topicID: The topic id

#### Returns

A future `Bool` indicating if the user is a moderator

### canPractice(user:​subjectID:​)

Checks if a user can practice in a given subject

``` swift
func canPractice(user: User, subjectID: Subject.ID) -> EventLoopFuture<Bool>
```

#### Parameters

  - user: The user to check
  - subjectID: The subject id

#### Returns

A future `Bool` indicating if the user is can practice

### verify(user:​with:​)

Verify the email for a given user

``` swift
func verify(user: User, with token: User.VerifyEmail.Token) -> EventLoopFuture<Void>
```

#### Parameters

  - user: The user to verify
  - token: The token

### verifyToken(for:​)

Returns te verify token for a given user

``` swift
func verifyToken(for userID: User.ID) -> EventLoopFuture<User.VerifyEmail.Token>
```

#### Parameters

  - userID: The id assosiated with the `User`
