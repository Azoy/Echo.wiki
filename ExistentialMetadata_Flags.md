# ExistentialMetadata.Flags

The flags that describe some existential metadata.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt32
```

### `numWitnessTables`

The number of witness tables that are needed for this existential.

``` swift
var numWitnessTables: Int
```

### `specialProtocol`

The kind of special protocol this is.

``` swift
var specialProtocol: SpecialProtocol
```

### `hasSuperclassConstraint`

Whether this existential has a superclass constraint.

``` swift
var hasSuperclassConstraint: Bool
```

### `isClassConstraint`

Whether this existential is class constrained. E.g. AnyObject constraint.

``` swift
var isClassConstraint: Bool
```
