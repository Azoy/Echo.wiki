# TupleMetadata

The metadata structure that represents a tuple type in Swift.

``` swift
public struct TupleMetadata: Metadata, LayoutWrapper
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

Backing tuple metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `numElements`

The number of elements in this tuple.

``` swift
var numElements: Int
```

### `labels`

An array of labels for each element in this tuple.

``` swift
var labels: [String]
```

### `elements`

An array of elements that describe each tuple more in depth, including
offset and type.

``` swift
var elements: [Element]
```
