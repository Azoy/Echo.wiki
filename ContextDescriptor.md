# ContextDescriptor

A context descriptor describes any entity in Swift that contains other
types or contexts.

``` swift
public protocol ContextDescriptor
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Requirements

### ptr

Backing context descriptor pointer.

``` swift
var ptr: UnsafeRawPointer
```
