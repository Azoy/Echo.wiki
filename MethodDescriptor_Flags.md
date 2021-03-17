# MethodDescriptor.Flags

Flags that describe a method descriptor.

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

The kind of method this is.

``` swift
var kind: Kind
```

### `isInstance`

Whether or not this method is an instance method.

``` swift
var isInstance: Bool
```

### `isDynamic`

Whether or not this method is dynamic.

``` swift
var isDynamic: Bool
```
