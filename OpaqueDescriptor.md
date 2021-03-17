# OpaqueDescriptor

Represents a descriptor for an opaque type.

``` swift
public struct OpaqueDescriptor: ContextDescriptor, LayoutWrapper
```

ABI Stability: Stable since the following

``` 
|    macOS    |  iOS/tvOS  |  watchOS  | Linux | Windows |
|-------------|------------|-----------|-------|---------|
| 10.15 <= .3 | 13.0 <= .3 | 6.0 <= .1 | NA    | NA      |
```

## Inheritance

[`ContextDescriptor`](./ContextDescriptor), `LayoutWrapper`

## Properties

### `ptr`

Backing OpaqueDescriptor pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `numUnderlyingTypes`

The number of underlying types for this opaque type.

``` swift
var numUnderlyingTypes: Int
```

### `underlyingTypeMangledNames`

An array of mangled type names of the underlying types composing this
opaque type.

``` swift
var underlyingTypeMangledNames: [UnsafeRawPointer]
```
