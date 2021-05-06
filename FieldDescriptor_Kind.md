# FieldDescriptor.Kind

A discriminator to determine what type of context this field descriptor
is describing.

``` swift
public enum Kind: UInt16 
```

## Inheritance

`UInt16`

## Enumeration Cases

### `` `struct` ``

``` swift
case `struct` = 0
```

### `` `class` ``

``` swift
case `class` = 1
```

### `` `enum` ``

``` swift
case `enum` = 2
```

### `multiPayloadEnum`

``` swift
case multiPayloadEnum = 3
```

### `` `protocol` ``

``` swift
case `protocol` = 4
```

### `classProtocol`

``` swift
case classProtocol = 5
```

### `objcProtocol`

``` swift
case objcProtocol = 6
```

### `objcClass`

``` swift
case objcClass = 7
```
