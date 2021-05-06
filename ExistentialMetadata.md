# ExistentialMetadata

The metadata structure that represents some existential type, mainly
`protocol`s, in Swift.

``` swift
public struct ExistentialMetadata: Metadata, LayoutWrapper 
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

Backing existential metadata pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `flags`

The flags specific to existential metadata.

``` swift
public var flags: Flags 
```

### `numProtocols`

The number of protocols that compose this existential type.

``` swift
public var numProtocols: Int 
```

### `superclass`

The superclass type that this existential is constrained to, if any.

``` swift
public var superclass: Any.Type? 
```

### `superclassMetadata`

The superclass metadata that this existential is constrained to, if any.

``` swift
public var superclassMetadata: Metadata? 
```

### `protocols`

An array of protocols that make up this existential.

``` swift
public var protocols: [ProtocolDescriptor] 
```
