# ForeignClassMetadata

The metadata structure that represents a foreign reference counted object
from another language that Swift observes.

``` swift
public struct ForeignClassMetadata: Metadata, LayoutWrapper
```

## Inheritance

`LayoutWrapper`, [`Metadata`](./Metadata)

## Properties

### `ptr`

Backing foreign class metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```
