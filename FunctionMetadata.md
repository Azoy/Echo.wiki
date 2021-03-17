# FunctionMetadata

The metadata structure that represents a function type in Swift.

``` swift
public struct FunctionMetadata: Metadata, LayoutWrapper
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

Backing function metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `flags`

The flags specific to function metadata.

``` swift
var flags: Flags
```

### `resultType`

The result type for this function.

``` swift
var resultType: Any.Type
```

### `resultMetadata`

The result type metadata for this function.

``` swift
var resultMetadata: Metadata
```

### `paramTypes`

An array of parameter types for this function.

``` swift
var paramTypes: [Any.Type]
```

### `paramMetadata`

An array of parameter type metadata for this function.

``` swift
var paramMetadata: [Metadata]
```

### `paramFlags`

An array of parameter flags that describe each parameter for this
function, if any.

``` swift
var paramFlags: [ParamFlags]
```
