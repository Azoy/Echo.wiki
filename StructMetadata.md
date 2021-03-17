# StructMetadata

The metadata structure that represents a `struct` type in Swift.

``` swift
public struct StructMetadata: TypeMetadata, LayoutWrapper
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

Backing struct metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `descriptor`

The struct context descriptor that describes this struct.

``` swift
var descriptor: StructDescriptor
```

### `fieldOffsets`

An array of field offsets for this struct's stored representation.

``` swift
var fieldOffsets: [Int]
```
