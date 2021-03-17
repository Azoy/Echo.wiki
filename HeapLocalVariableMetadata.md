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

`LayoutWrapper`, [`Metadata`](./Metadata)

## Properties

### `ptr`

Backing heap local variable metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `offsetToFirstCapture`

``` swift
var offsetToFirstCapture: Int
```

### `captureDescription`

``` swift
var captureDescription: UnsafePointer<CChar>
```
