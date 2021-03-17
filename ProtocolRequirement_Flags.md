# ProtocolRequirement.Flags

The flags that describe a protocol requirement.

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

The kind of protocol requirement this is.

``` swift
var kind: Kind
```

### `isInstance`

Whether this protocol requirement is some instance requirement.

``` swift
var isInstance: Bool
```
