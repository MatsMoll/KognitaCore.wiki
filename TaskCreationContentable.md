# TaskCreationContentable

``` swift
public protocol TaskCreationContentable 
```

## Default Implementations

### `basicValidations(_:)`

``` swift
public static func basicValidations(_ validations: inout Validations) 
```

### `validations(_:)`

``` swift
public static func validations(_ validations: inout Validations) 
```

## Requirements

### description

``` swift
var description: String? 
```

### question

``` swift
var question: String 
```

### isTestable

``` swift
var isTestable: Bool 
```

### isDraft

``` swift
var isDraft: Bool 
```

### examID

The semester of the exam

``` swift
var examID: Exam.ID? 
```

### resources

The resources assosiated with a task

``` swift
var resources: [Resource.Create] 
```
