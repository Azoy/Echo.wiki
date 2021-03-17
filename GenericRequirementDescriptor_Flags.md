# GenericRequirementDescriptor.Flags

The flags that describe a generic requirement.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt32
```

### `kind`

The kind of generic requirement this is.

``` swift
var kind: GenericRequirementKind
```

### `hasExtraArgument`

Whether this generic requirement has an "extra" argument.

``` swift
var hasExtraArgument: Bool
```

### `hasKeyArgument`

Whether this generic requirement has a "key" argument.

``` swift
var hasKeyArgument: Bool
```
