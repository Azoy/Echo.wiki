# MetadataInitializationKind

A discriminator to determine what kind of initialization this metadata goes
through, if any.

``` swift
public enum MetadataInitializationKind: UInt16 
```

## Inheritance

`UInt16`

## Enumeration Cases

### `none`

``` swift
case none = 0
```

### `singleton`

``` swift
case singleton = 1
```

### `foreign`

``` swift
case foreign = 2
```
