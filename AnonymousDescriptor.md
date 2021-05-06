# AnonymousDescriptor

An anonymous descriptor describes a context which is anonymous, like a
function or a private declaration will have an anonymous parent context.

``` swift
public struct AnonymousDescriptor: ContextDescriptor, LayoutWrapper 
```

ABI Stability:

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

[`ContextDescriptor`](./ContextDescriptor), [`LayoutWrapper`](./LayoutWrapper)

## Properties

### `ptr`

``` swift
public let ptr: UnsafeRawPointer
```

### `anonymousFlags`

The specific flags that describe an anonymous descriptor.

``` swift
public var anonymousFlags: Flags 
```

### `mangledName`

The trailing mangled name for the anonymous context.

``` swift
public var mangledName: String? 
```
