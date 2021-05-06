# ProtocolRequirement.Kind

A discriminator to determine what kind of protocol requirement this is.

``` swift
public enum Kind: UInt8 
```

## Inheritance

`UInt8`

## Enumeration Cases

### `baseProtocol`

``` swift
case baseProtocol
```

### `method`

``` swift
case method
```

### `` `init` ``

``` swift
case `init`
```

### `getter`

``` swift
case getter
```

### `setter`

``` swift
case setter
```

### `readCoroutine`

``` swift
case readCoroutine
```

### `modifyCoroutine`

``` swift
case modifyCoroutine
```

### `associatedTypeAccessFunction`

``` swift
case associatedTypeAccessFunction
```

### `associatedConformanceAccessFunction`

``` swift
case associatedConformanceAccessFunction
```
