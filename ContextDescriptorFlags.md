# ContextDescriptorFlags

The flags which describe a context descriptor.

``` swift
public struct ContextDescriptorFlags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt32
```

### `kind`

The kind of context this descriptor is.

``` swift
var kind: ContextDescriptorKind
```

### `isUnique`

Whether this context is "unique".

``` swift
var isUnique: Bool
```

### `isGeneric`

Whether or not this context is generic and has a generic context.

``` swift
var isGeneric: Bool
```

### `version`

The version number for this context descriptor.

``` swift
var version: UInt8
```
