# ContextDescriptorFlags

The flags which describe a context descriptor.

``` swift
public struct ContextDescriptorFlags 
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
public let bits: UInt32
```

### `kind`

The kind of context this descriptor is.

``` swift
public var kind: ContextDescriptorKind 
```

### `isUnique`

Whether this context is "unique".

``` swift
public var isUnique: Bool 
```

### `isGeneric`

Whether or not this context is generic and has a generic context.

``` swift
public var isGeneric: Bool 
```

### `version`

The version number for this context descriptor.

``` swift
public var version: UInt8 
```
