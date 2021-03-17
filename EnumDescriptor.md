# EnumDescriptor

An enum descriptor that describes some enum context.

``` swift
public struct EnumDescriptor: TypeContextDescriptor, LayoutWrapper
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

### `numPayloadCases`

The number of enum cases which have payloads (associated types).
Ex. case number(Int)

``` swift
var numPayloadCases: Int
```

### `payloadSizeOffset`

The payload size offset is the number of words from the metadata pointer
to the payload size, if any.

``` swift
var payloadSizeOffset: Int
```

### `hasPayloadSizeOffset`

Whether or not this enum has a payload size offset.

``` swift
var hasPayloadSizeOffset: Bool
```

### `numEmptyCases`

The number of enum cases that have no payload.
Ex. case blue

``` swift
var numEmptyCases: Int
```

### `numCases`

The total number of cases this enum has.

``` swift
var numCases: Int
```

### `foreignMetadataInitialization`

The foreign metadata initialization info for this enum metadata, if it
has any.

``` swift
var foreignMetadataInitialization: ForeignMetadataInitialization?
```

### `singletonMetadataInitialization`

The singleton metadata initialization info for this enum metadata, if it
has any.

``` swift
var singletonMetadataInitialization: SingletonMetadataInitialization?
```
