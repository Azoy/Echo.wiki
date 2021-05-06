# VTableDescriptorHeader

Structure that helps in determining where the vtable for a class is within
the type metadata and how many vtable entries there are.

``` swift
public struct VTableDescriptorHeader: LayoutWrapper 
```

## Inheritance

[`LayoutWrapper`](./LayoutWrapper)

## Properties

### `offset`

The offset to the vtable from the class metadata.

``` swift
public var offset: Int 
```

### `size`

The number of vtable methods.

``` swift
public var size: Int 
```
