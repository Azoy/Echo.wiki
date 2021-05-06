# ProtocolRequirement.Flags

The flags that describe a protocol requirement.

``` swift
public struct Flags 
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
public let bits: UInt32
```

### `kind`

The kind of protocol requirement this is.

``` swift
public var kind: Kind 
```

### `isInstance`

Whether this protocol requirement is some instance requirement.

``` swift
public var isInstance: Bool 
```
