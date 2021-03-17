# FunctionMetadata.Flags

The flags that describe some function metadata.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: Int
```

### `numParams`

The number of parameters in this function.

``` swift
var numParams: Int
```

### `convention`

The calling convention for this function.

``` swift
var convention: FunctionConvention
```

### `` `throws` ``

Whether or not this function throws.

``` swift
var `throws`: Bool
```

### `hasParamFlags`

Whether or not this function has parameter flags describing the
parameters.

``` swift
var hasParamFlags: Bool
```

### `isEscaping`

Whether or not this function is @escaping.

``` swift
var isEscaping: Bool
```
