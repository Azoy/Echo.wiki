# ForeignClassMetadata

The metadata structure that represents a foreign reference counted object
from another language that Swift observes.

``` swift
public struct ForeignClassMetadata: Metadata, LayoutWrapper 
```

## Inheritance

[`Metadata`](./Metadata), [`LayoutWrapper`](./LayoutWrapper)

## Properties

### `ptr`

Backing foreign class metadata pointer.

``` swift
public let ptr: UnsafeRawPointer
```
