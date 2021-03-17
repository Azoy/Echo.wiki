# AnonymousDescriptor.Flags

The specific flags that describe an anonymous descriptor.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt16
```

### `hasMangledName`

Whether or not this anonymous descriptor has a trailing mangled name
to debug the context.

``` swift
var hasMangledName: Bool
```
