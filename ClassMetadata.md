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

[`TypeMetadata`](./TypeMetadata), [`LayoutWrapper`](./LayoutWrapper)

## Properties

### `ptr`

Backing class metadata pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `descriptor`

The class context descriptor that describes this class.

``` swift
public var descriptor: ClassDescriptor 
```

### `isaPointer`

The Objective-C ISA pointer, if it has one.

``` swift
public var isaPointer: UnsafeRawPointer? 
```

### `superclassType`

The superclass type that this class inherits from, if it inherits one at
all.

``` swift
public var superclassType: Any.Type? 
```

### `superclassMetadata`

The superclass type metadata that this class inherits from, it it inherits
one at all.

``` swift
public var superclassMetadata: ClassMetadata? 
```

### `classAddressPoint`

The offset of the address point within the class.

``` swift
public var classAddressPoint: Int 
```

### `flags`

The specific flags that describe this class metadata.

``` swift
public var flags: Flags 
```

### `classSize`

The size of the class including headers and suffixes.

``` swift
public var classSize: Int 
```

### `isSwiftClass`

Whether or not this class was defined in Swift.

``` swift
public var isSwiftClass: Bool 
```

### `instanceAddressPoint`

The address point for instances of this type.

``` swift
public var instanceAddressPoint: Int 
```

### `instanceSize`

The required size of instances of this type.

``` swift
public var instanceSize: Int 
```

### `instanceAlignmentMask`

The alignment mask of the address point for instances of this type.

``` swift
public var instanceAlignmentMask: Int 
```

### `fieldOffsets`

An array of field offsets for this class's stored representation.

``` swift
public var fieldOffsets: [Int] 
```
