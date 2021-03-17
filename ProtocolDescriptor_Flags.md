# ProtocolDescriptor.Flags

The flags that describe a protocol descriptor.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt16
```

### `hasClassConstraint`

Whether this protocol descriptor has a class constraint.
E.g. AnyObject constraint.

``` swift
var hasClassConstraint: Bool
```

### `isResilient`

Whether this protocol is built for resilience.

``` swift
var isResilient: Bool
```

### `specialProtocol`

The special protocol kind this protocol is, if it is one.

``` swift
var specialProtocol: SpecialProtocol
```
