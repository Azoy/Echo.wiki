# HeapLocalVariableMetadata

The metadata structure that represents local variables that are heap
allocated.

``` swift
public struct HeapLocalVariableMetadata: Metadata, LayoutWrapper 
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

Backing heap local variable metadata pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `offsetToFirstCapture`

``` swift
public var offsetToFirstCapture: Int 
```

### `captureDescription`

``` swift
public var captureDescription: UnsafePointer<CChar> 
```
