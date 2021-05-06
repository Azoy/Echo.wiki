# StructDescriptor

A struct descriptor that describes some structure context.

``` swift
public struct StructDescriptor: TypeContextDescriptor, LayoutWrapper 
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

[`TypeContextDescriptor`](./TypeContextDescriptor), [`LayoutWrapper`](./LayoutWrapper)

## Properties

### `ptr`

Backing context descriptor pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `numFields`

The number of stored properties this struct defines.

``` swift
public var numFields: Int 
```

### `fieldOffsetVectorOffset`

The number of words from the metadata pointer to the vector of field
offsets for this struct.
E.g. If this is 2:​
let fieldOffsetVector = metadataPtr + MemoryLayout<Int>.size \* 2
// fieldOffsetVector is a buffer pointer to Int32's that tell the
// stored offset for a specific field at index i.

``` swift
public var fieldOffsetVectorOffset: Int 
```

### `foreignMetadataInitialization`

The foreign metadata initialization info for this struct metadata, if it
has any.

``` swift
public var foreignMetadataInitialization: ForeignMetadataInitialization? 
```

### `singletonMetadataInitialization`

The singleton metadata initialization info for this struct metadata, if it
has any.

``` swift
public var singletonMetadataInitialization: SingletonMetadataInitialization? 
```
