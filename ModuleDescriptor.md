# ModuleDescriptor

A module descriptor that describes some Swift module.

``` swift
public struct ModuleDescriptor: ContextDescriptor, LayoutWrapper
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

[`ContextDescriptor`](./ContextDescriptor), `LayoutWrapper`

## Properties

### `ptr`

Backing context descriptor pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `name`

The name of the compiled Swift module.

``` swift
var name: String
```
