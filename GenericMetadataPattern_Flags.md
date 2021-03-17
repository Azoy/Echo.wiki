# GenericMetadataPattern.Flags

Flags that describe this generic metadata pattern.

``` swift
public struct Flags
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
let bits: UInt32
```

### `hasExtraDataPattern`

Whether or not this metadata pattern has an extra pattern.

``` swift
var hasExtraDataPattern: Bool
```

### `hasTrailingFlags`

Whether or not the metadata of this pattern have trailing flags.

``` swift
var hasTrailingFlags: Bool
```

### `valueMetadataKind`

The kind of metadata this value metadata pattern is.

``` swift
var valueMetadataKind: MetadataKind
```

### `classHasImmediateMembersPattern`

Whether or not this class pattern has an immediate member pattern.

``` swift
var classHasImmediateMembersPattern: Bool
```
