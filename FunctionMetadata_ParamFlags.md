# FunctionMetadata.ParamFlags

The flags that represent some function parameter.

``` swift
public struct ParamFlags 
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
public let bits: UInt32
```

### `valueOwnership`

The value ownership kind for this parameter.

``` swift
public var valueOwnership: ValueOwnership 
```

### `isVariadic`

Whether or not this parameter is variadic. E.g. Int...

``` swift
public var isVariadic: Bool 
```

### `isAutoclosure`

Whether or not this parameter is marked @autoclosure

``` swift
public var isAutoclosure: Bool 
```
