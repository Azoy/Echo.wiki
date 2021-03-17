# GenericParameterDescriptor

The flags that describe a generic parameter.

``` swift
public struct GenericParameterDescriptor
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt8
```

### `kind`

The kind of generic parameter this is.

``` swift
var kind: GenericParameterKind
```

### `hasExtraArgument`

Unsure what this means, it's always false for the time being.

``` swift
var hasExtraArgument: Bool
```

### `hasKeyArgument`

"Key" refers to a generic param whose metadata is provided at runtime.
Non-key would mean we derive the generic parameter from elsewhere.

``` swift
var hasKeyArgument: Bool
```
