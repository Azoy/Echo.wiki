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

[`TypeMetadata`](./TypeMetadata), [`LayoutWrapper`](./LayoutWrapper)

## Properties

### `ptr`

Backing struct metadata pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `descriptor`

The struct context descriptor that describes this struct.

``` swift
public var descriptor: StructDescriptor 
```

### `fieldOffsets`

An array of field offsets for this struct's stored representation.

``` swift
public var fieldOffsets: [Int] 
```
