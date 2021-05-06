# ValueOwnership

A discriminator to determine what the ownership rules are (currently) for
a function parameter.

``` swift
public enum ValueOwnership: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `` `default` ``

The default ownership rule for all Swift parameters, which might mean
shared or owned.

``` swift
case `default` = 0
```

### `` `inout` ``

Inout refers to passing a value by reference for mutation.

``` swift
case `inout` = 1
```

### `shared`

Shared refers to passing a value by reference, but without mutation.
Similar to Rust's immutable borrow.

``` swift
case shared = 2
```

### `owned`

Owned refers to passing a value via copy.

``` swift
case owned = 3
```
