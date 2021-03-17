# FieldDescriptor

A special descriptor that describes a type's fields.

``` swift
public struct FieldDescriptor: LayoutWrapper
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

`LayoutWrapper`

## Properties

### `hasMangledTypeName`

Whether or not this field descriptor has a mangled name.

``` swift
var hasMangledTypeName: Bool
```

### `mangledTypeName`

The mangled name for this field descriptor.

``` swift
var mangledTypeName: UnsafeRawPointer
```

### `superclass`

The superclass mangled name for a class.

``` swift
var superclass: UnsafeRawPointer
```

### `kind`

The kind of field descriptor this is.

``` swift
var kind: Kind
```

### `recordSize`

The size in bytes of each field record.

``` swift
var recordSize: Int
```

### `numFields`

The number of fields (properties) that this type declares.

``` swift
var numFields: Int
```

### `records`

An array of this type's field records.

``` swift
var records: [FieldRecord]
```
