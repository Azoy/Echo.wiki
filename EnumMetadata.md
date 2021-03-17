# EnumMetadata

The metadata structure that represents an `enum` type in Swift.

``` swift
public struct EnumMetadata: TypeMetadata, LayoutWrapper
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

`LayoutWrapper`, [`TypeMetadata`](./TypeMetadata)

## Properties

### `ptr`

Backing enum metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `descriptor`

The enum context descriptor that describes this enum.

``` swift
var descriptor: EnumDescriptor
```
