# Extensions on Model

## Nested Type Aliases

### `DBID`

``` swift
public typealias DBID<Value> = IDProperty<Self, Value>
        where Value: Codable
```
