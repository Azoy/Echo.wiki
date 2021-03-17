# FunctionMetadata.ParamFlags

The flags that represent some function parameter.

``` swift
public struct ParamFlags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt32
```

### `valueOwnership`

The value ownership kind for this parameter.

``` swift
var valueOwnership: ValueOwnership
```

### `isVariadic`

Whether or not this parameter is variadic. E.g. Int...

``` swift
var isVariadic: Bool
```

### `isAutoclosure`

Whether or not this parameter is marked @autoclosure

``` swift
var isAutoclosure: Bool
```
