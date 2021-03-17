# TupleMetadata.Element

The structure that represents a tuple element in some tuple metadata.

``` swift
public struct Element: LayoutWrapper
```

## Inheritance

`LayoutWrapper`

## Properties

### `type`

The type for this tuple element.

``` swift
var type: Any.Type
```

### `metadata`

The metadata for the type for this tuple element.

``` swift
var metadata: Metadata
```

### `offset`

The offset in bytes to this element from a tuple pointer.

``` swift
var offset: Int
```
