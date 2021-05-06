# ExistentialContainer

An existential container is a type in Swift that contains some struct or
class with information of what the type it's containing is, and the witness
tables needed that the existential (protocol) is.

``` swift
public struct ExistentialContainer 
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Properties

### `base`

The base any existential, also known as Any.

``` swift
public var base: AnyExistentialContainer
```

### `witnessTable`

A pointer to the witness table.

``` swift
public var witnessTable: WitnessTable
```
