# MethodDescriptor.Flags

Flags that describe a method descriptor.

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

The kind of method this is.

``` swift
public var kind: Kind 
```

### `isInstance`

Whether or not this method is an instance method.

``` swift
public var isInstance: Bool 
```

### `isDynamic`

Whether or not this method is dynamic.

``` swift
public var isDynamic: Bool 
```
