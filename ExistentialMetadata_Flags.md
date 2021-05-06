# ExistentialMetadata.Flags

The flags that describe some existential metadata.

``` swift
public struct Flags 
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
public let bits: UInt32
```

### `numWitnessTables`

The number of witness tables that are needed for this existential.

``` swift
public var numWitnessTables: Int 
```

### `specialProtocol`

The kind of special protocol this is.

``` swift
public var specialProtocol: SpecialProtocol 
```

### `hasSuperclassConstraint`

Whether this existential has a superclass constraint.

``` swift
public var hasSuperclassConstraint: Bool 
```

### `isClassConstraint`

Whether this existential is class constrained. E.g. AnyObject constraint.

``` swift
public var isClassConstraint: Bool 
```
