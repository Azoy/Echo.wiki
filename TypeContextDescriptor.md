# TypeContextDescriptor

A type context descriptor is a context descriptor who defines some new type.
This includes structs, classes, and enums. Protocols also define a new type,
but aren't considered type context descriptors.

``` swift
public protocol TypeContextDescriptor: ContextDescriptor 
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

[`ContextDescriptor`](./ContextDescriptor)

## Default Implementations

### `typeFlags`

The flags that describe this type context descriptor.

``` swift
public var typeFlags: TypeContextDescriptorFlags 
```

### `name`

The name of this type.

``` swift
public var name: String 
```

### `accessor`

The metadata access function.

``` swift
public var accessor: MetadataAccessFunction 
```

### `isReflectable`

Whether or not this type has a field descriptor.

``` swift
public var isReflectable: Bool 
```

### `fields`

The field descriptor that describes the stored representation of this
type.

``` swift
public var fields: FieldDescriptor 
```

### `typeGenericContext`

The generic context that is unique to type context descriptors.

``` swift
public var typeGenericContext: TypeGenericContext 
```

## Requirements

### typeFlags

The flags that describe this type context descriptor.

``` swift
var typeFlags: TypeContextDescriptorFlags 
```

### name

The name of this type.

``` swift
var name: String 
```

### accessor

The metadata access function.

``` swift
var accessor: MetadataAccessFunction 
```

### fields

The field descriptor that describes the stored representation of this
type.

``` swift
var fields: FieldDescriptor 
```

### foreignMetadataInitialization

If this type has foreign metadata initialization, return it.

``` swift
var foreignMetadataInitialization: ForeignMetadataInitialization? 
```

### singletonMetadataInitialization

If this type has singleton metadata initialization, return it.

``` swift
var singletonMetadataInitialization: SingletonMetadataInitialization? 
```
