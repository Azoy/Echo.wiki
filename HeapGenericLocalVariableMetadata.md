# HeapGenericLocalVariableMetadata

The metadata structure that represents generic boxes that are instantiated
at runtime.

``` swift
public struct HeapGenericLocalVariableMetadata: Metadata, LayoutWrapper
```

ABI Stability: Unstable across all platforms

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| NA    | NA       | NA      | NA    | NA      |
```

## Inheritance

`LayoutWrapper`, [`Metadata`](./Metadata)

## Properties

### `ptr`

Backing heap generic local variable metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `offset`

The offset from the box pointer to the value.

``` swift
var offset: Int
```

### `boxedType`

The boxed type.

``` swift
var boxedType: Any.Type
```

### `boxedMetadata`

The metadata for the boxed type.

``` swift
var boxedMetadata: Metadata
```
