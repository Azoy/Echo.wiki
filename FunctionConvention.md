# FunctionConvention

A discriminator to determine what calling convention a function has.

``` swift
public enum FunctionConvention: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `swift`

``` swift
case swift = 0
```

### `block`

``` swift
case block = 1
```

### `thin`

``` swift
case thin = 2
```

### `c`

``` swift
case c = 3
```
