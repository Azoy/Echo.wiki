# ClassMetadata.Flags

The flags that describe some class metadata.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt32
```

### `isSwiftPreStableABI`

Whether this class uses pre Swift 5.0 ABI.

``` swift
var isSwiftPreStableABI: Bool
```

### `usesSwiftRefCounting`

Whether this class uses Swift's native reference counting mechanism.

``` swift
var usesSwiftRefCounting: Bool
```

### `hasCustomObjCName`

Whether this class has a custom Objective-C name.

``` swift
var hasCustomObjCName: Bool
```
