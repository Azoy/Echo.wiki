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

`LayoutWrapper`, [`Metadata`](./Metadata)

## Properties

### `ptr`

Backing existential metatype metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `instanceType`

The existential instance type that this metatype wraps.

``` swift
var instanceType: Any.Type
```

### `instanceMetadata`

The metadata for the existential instance type that this metatype wraps.

``` swift
var instanceMetadata: ExistentialMetadata
```

### `flags`

The flags specific to existential metadata.

``` swift
var flags: ExistentialMetadata.Flags
```
