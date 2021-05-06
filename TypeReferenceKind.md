# TypeReferenceKind

The type of reference this is to some type.

``` swift
public enum TypeReferenceKind: UInt16 
```

## Inheritance

`UInt16`

## Enumeration Cases

### `directTypeDescriptor`

This is a direct relative reference to the type's context descriptor.

``` swift
case directTypeDescriptor = 0x0
```

### `indirectTypeDescriptor`

This is an indirect relative reference to the type's context descriptor.

``` swift
case indirectTypeDescriptor = 0x1
```

### `directObjCClass`

This is a direct relative reference to some Objective-C class metadata.

``` swift
case directObjCClass = 0x2
```

### `indirectObjCClass`

This is an indirect relative reference to some Objective-C class metadata.

``` swift
case indirectObjCClass = 0x3
```
