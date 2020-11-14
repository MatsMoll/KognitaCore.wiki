# MultipleChoiceTask.Submit

The content needed to submit a answer to a `MultipleChoiseTask`

``` swift
public struct Submit: Content, TaskSubmitable
```

## Inheritance

`Content`, [`TaskSubmitable`](./TaskSubmitable)

## Properties

### `timeUsed`

The time used to answer the question

``` swift
let timeUsed: TimeInterval?
```

### `choises`

The choise id's

``` swift
let choises: [MultipleChoiceTaskChoice.ID]
```

### `taskIndex`

``` swift
var taskIndex: Int
```
