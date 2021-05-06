# ValueWitnessTable.Flags

The flags that describe some value witness table.

``` swift
public struct Flags 
```

## Properties

### `bits`

Flags as represented in bits.

``` swift
public let bits: UInt32
```

### `alignment`

The alignment for this type.

``` swift
public var alignment: Int 
```

### `isValueInline`

Whether or not this value can be stored inline in an existential
container.

``` swift
public var isValueInline: Bool 
```

### `isPOD`

Whether or not this type is a "plain old datatype"

``` swift
public var isPOD: Bool 
```

### `isBitwiseTakable`

Whether or not this type is bitwise takable.

``` swift
public var isBitwiseTakable: Bool 
```

### `hasEnumWitnesses`

Whether or not this value witness table has enum witnesses. This is only
true for enum and optional metadata.

``` swift
public var hasEnumWitnesses: Bool 
```

### `isIncomplete`

Whether or not this value witness table is incomplete.

``` swift
public var isIncomplete: Bool 
```
