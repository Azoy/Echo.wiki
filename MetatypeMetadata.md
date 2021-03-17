# MetatypeMetadata

The metadata structure that represents a metatype wrapping some instance
type.

``` swift
public struct MetatypeMetadata: Metadata, LayoutWrapper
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

Backing metatype metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `instanceType`

The instance type that this metatype wraps.

``` swift
var instanceType: Any.Type
```

### `instanceMetadata`

The metadata for the instance type this metatype wraps.

``` swift
var instanceMetadata: Metadata
```
