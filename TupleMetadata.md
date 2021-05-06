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

[`Metadata`](./Metadata), [`LayoutWrapper`](./LayoutWrapper)

## Properties

### `ptr`

Backing tuple metadata pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `numElements`

The number of elements in this tuple.

``` swift
public var numElements: Int 
```

### `labels`

An array of labels for each element in this tuple.

``` swift
public var labels: [String] 
```

### `elements`

An array of elements that describe each tuple more in depth, including
offset and type.

``` swift
public var elements: [Element] 
```
