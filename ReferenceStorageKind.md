# ReferenceStorageKind

A discriminator to determine what kind of reference storage modifier a field
is.

``` swift
public enum ReferenceStorageKind: String 
```

## Inheritance

`String`

## Enumeration Cases

### `none`

A normal field declaration.
E.g. let someClass:​ SomeClass

``` swift
case none = ""
```

### `weak`

A weak field declaration.
E.g. weak var someClass:​ SomeClass?

``` swift
case weak = "Xw"
```

### `unowned`

An unowned field declaration.
E.g. unowned let someClass:​ SomeClass

``` swift
case unowned = "Xo"
```

### `unmanaged`

An unmanaged field declaration.
E.g. unowned(unsafe) let someClass:​ SomeClass

``` swift
case unmanaged = "Xu"
```
