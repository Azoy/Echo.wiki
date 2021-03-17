# ClassMetadata

The metadata structure that represents a `class` type in Swift.

``` swift
public struct ClassMetadata: TypeMetadata, LayoutWrapper
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

`LayoutWrapper`, [`TypeMetadata`](./TypeMetadata)

## Properties

### `ptr`

Backing class metadata pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `descriptor`

The class context descriptor that describes this class.

``` swift
var descriptor: ClassDescriptor
```

### `isaPointer`

The Objective-C ISA pointer, if it has one.

``` swift
var isaPointer: UnsafeRawPointer?
```

### `superclassType`

The superclass type that this class inherits from, if it inherits one at
all.

``` swift
var superclassType: Any.Type?
```

### `superclassMetadata`

The superclass type metadata that this class inherits from, it it inherits
one at all.

``` swift
var superclassMetadata: ClassMetadata?
```

### `classAddressPoint`

The offset of the address point within the class.

``` swift
var classAddressPoint: Int
```

### `flags`

The specific flags that describe this class metadata.

``` swift
var flags: Flags
```

### `classSize`

The size of the class including headers and suffixes.

``` swift
var classSize: Int
```

### `isSwiftClass`

Whether or not this class was defined in Swift.

``` swift
var isSwiftClass: Bool
```

### `instanceAddressPoint`

The address point for instances of this type.

``` swift
var instanceAddressPoint: Int
```

### `instanceSize`

The required size of instances of this type.

``` swift
var instanceSize: Int
```

### `instanceAlignmentMask`

The alignment mask of the address point for instances of this type.

``` swift
var instanceAlignmentMask: Int
```

### `fieldOffsets`

An array of field offsets for this class's stored representation.

``` swift
var fieldOffsets: [Int]
```
