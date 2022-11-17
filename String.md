# Extensions on String

## Methods

### `hrefs()`

``` swift
public func hrefs() -> [PageLink] 
```

### `validateWith(regex:)`

Validates a string with a regex expression

``` swift
public func validateWith(regex: String) throws -> Bool 
```

#### Parameters

  - regex: The regex to use when validating

#### Throws

If invalid regex

#### Returns

True or false based on the result
