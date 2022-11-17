# Extensions on Date

## Properties

### `now`

``` swift
public static var now: Date 
```

### `isToday`

``` swift
public var isToday: Bool 
```

## Methods

### `formatted(dateStyle:timeStyle:)`

Formats a `Date` into a localized format

``` swift
public func formatted(dateStyle: DateFormatter.Style = .short, timeStyle: DateFormatter.Style = .short) -> String 
```

#### Parameters

  - dateStyle: The date style to use
  - timeStyle: The time style to use

#### Returns

Returns a string that is formated
