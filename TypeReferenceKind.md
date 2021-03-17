# TypeReferenceKind

The type of reference this is to some type.

``` swift
public enum TypeReferenceKind
```

## Inheritance

`UInt16`

## Enumeration Cases

### `directTypeDescriptor`

This is a direct relative reference to the type's context descriptor.

``` swift
case directTypeDescriptor
```

### `indirectTypeDescriptor`

This is an indirect relative reference to the type's context descriptor.

``` swift
case indirectTypeDescriptor
```

### `directObjCClass`

This is a direct relative reference to some Objective-C class metadata.

``` swift
case directObjCClass
```

### `indirectObjCClass`

This is an indirect relative reference to some Objective-C class metadata.

``` swift
case indirectObjCClass
```
