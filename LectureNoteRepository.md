# LectureNoteRepository

``` swift
public protocol LectureNoteRepository 
```

## Requirements

### create(from:​by:​)

``` swift
func create(from content: LectureNote.Create.Data, by user: User) throws -> EventLoopFuture<LectureNote.ID>
```

### update(id:​with:​by:​)

``` swift
func update(id: LectureNote.ID, with content: LectureNote.Create.Data, by user: User) throws -> EventLoopFuture<Void>
```

### find(id:​)

``` swift
func find(id: LectureNote.ID) -> EventLoopFuture<LectureNote>
```
