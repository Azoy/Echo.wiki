# ClassDescriptor

A class descriptor that descibes some class context.

``` swift
public struct ClassDescriptor: TypeContextDescriptor, LayoutWrapper
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

`LayoutWrapper`, [`TypeContextDescriptor`](./TypeContextDescriptor)

## Properties

### `ptr`

Backing context descriptor pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `superclass`

The mangled type name for this class's superclass, if it has one.

``` swift
var superclass: UnsafeRawPointer
```

### `negativeSize`

The negative size of the metadata objects in this class.

``` swift
var negativeSize: Int
```

### `positiveSize`

The positive size of the metadata objects in this class.

``` swift
var positiveSize: Int
```

### `numMembers`

The number of members this class defines. This is both properties and
methods.

``` swift
var numMembers: Int
```

### `numFields`

The number of properties this class declares (not including superclass)
properties).

``` swift
var numFields: Int
```

### `fieldOffsetVectorOffset`

The number of words away the field offset vector is from canonical
metadata pointer.

``` swift
var fieldOffsetVectorOffset: Int
```

### `resilientSuperclass`

A pointer to the resilient superclass. This pointer differs in type
depending on what typeFlags.resilientSuperclassRefKind returns.

``` swift
var resilientSuperclass: UnsafeRawPointer?
```

### `foreignMetadataInitialization`

The foreign metadata initialization info for this class metadata, if it
has any.

``` swift
var foreignMetadataInitialization: ForeignMetadataInitialization?
```

### `singletonMetadataInitialization`

The singleton metadata initialization info for this class metadata, if it
has any.

``` swift
var singletonMetadataInitialization: SingletonMetadataInitialization?
```

### `vtableHeader`

The VTable header information for this class, if it has a vtable.

``` swift
var vtableHeader: VTableDescriptorHeader?
```

### `methodDescriptors`

An array of all of the method descriptors for this class for the entries
in the vtable, if this class has a vtable.

``` swift
var methodDescriptors: [MethodDescriptor]
```

### `overrideTableHeader`

The override table header indicating how many method overrides there are
for this class, if it has an override table.

``` swift
var overrideTableHeader: OverrideTableHeader?
```

### `methodOverrideDescriptors`

An array of all of the method override descriptors, if this class has an
override table.

``` swift
var methodOverrideDescriptors: [MethodOverrideDescriptor]
```
