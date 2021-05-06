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

[`LayoutWrapper`](./LayoutWrapper)

## Properties

### `hasMangledTypeName`

Whether or not this field descriptor has a mangled name.

``` swift
public var hasMangledTypeName: Bool 
```

### `mangledTypeName`

The mangled name for this field descriptor.

``` swift
public var mangledTypeName: UnsafeRawPointer 
```

### `superclass`

The superclass mangled name for a class.

``` swift
public var superclass: UnsafeRawPointer 
```

### `kind`

The kind of field descriptor this is.

``` swift
public var kind: Kind 
```

### `recordSize`

The size in bytes of each field record.

``` swift
public var recordSize: Int 
```

### `numFields`

The number of fields (properties) that this type declares.

``` swift
public var numFields: Int 
```

### `records`

An array of this type's field records.

``` swift
public var records: [FieldRecord] 
```
