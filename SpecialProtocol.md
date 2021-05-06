# SpecialProtocol

A discriminator to determine the special protocolness of an existential.

``` swift
public enum SpecialProtocol: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `none`

Every other protocol (not special at all, sorry.)

``` swift
case none = 0
```

### `error`

Swift.Error

``` swift
case error = 1
```
