# FieldRecord.Flags

The flags which describe a field record.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt32
```

### `isIndirectCase`

Whether this is an enum case that's also `indirect`

``` swift
var isIndirectCase: Bool
```

### `isVar`

Whether this is a stored property that is `var`

``` swift
var isVar: Bool
```
