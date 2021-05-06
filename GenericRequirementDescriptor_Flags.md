# GenericRequirementDescriptor.Flags

The flags that describe a generic requirement.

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

The kind of generic requirement this is.

``` swift
public var kind: GenericRequirementKind 
```

### `hasExtraArgument`

Whether this generic requirement has an "extra" argument.

``` swift
public var hasExtraArgument: Bool 
```

### `hasKeyArgument`

Whether this generic requirement has a "key" argument.

``` swift
public var hasKeyArgument: Bool 
```
