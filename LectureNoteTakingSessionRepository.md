# LectureNoteTakingSessionRepository

``` swift
public protocol LectureNoteTakingSessionRepository 
```

## Requirements

### create(for:​)

``` swift
func create(for user: User) -> EventLoopFuture<LectureNote.TakingSession>
```

### isOwnerOf(sessionID:​userID:​)

``` swift
func isOwnerOf(sessionID: LectureNote.TakingSession.ID, userID: User.ID) -> EventLoopFuture<Bool>
```
