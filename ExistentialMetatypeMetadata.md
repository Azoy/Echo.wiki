# ExistentialMetatypeMetadata

The metadata structure that represents a metatype wrapping an existential
type.

``` swift
public struct ExistentialMetatypeMetadata: Metadata, LayoutWrapper 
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

Backing existential metatype metadata pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `instanceType`

The existential instance type that this metatype wraps.

``` swift
public var instanceType: Any.Type 
```

### `instanceMetadata`

The metadata for the existential instance type that this metatype wraps.

``` swift
public var instanceMetadata: ExistentialMetadata 
```

### `flags`

The flags specific to existential metadata.

``` swift
public var flags: ExistentialMetadata.Flags 
```
