# TypeContextDescriptorFlags

The flags which describe a type's context descriptor.

``` swift
public struct TypeContextDescriptorFlags
```

## Properties

### `bits`

Flags as represetned in bits.

``` swift
let bits: UInt64
```

### `metadataInitKind`

The metadata initialization kind, if any.

``` swift
var metadataInitKind: MetadataInitializationKind
```

### `hasImportInfo`

Whether this type context has any import information.

``` swift
var hasImportInfo: Bool
```

### `resilientSuperclassRefKind`

The resilient superclass type reference kind.

``` swift
var resilientSuperclassRefKind: TypeReferenceKind
```

### `classAreImmediateMembersNegative`

Whether or not this class has any immediate members negative.

``` swift
var classAreImmediateMembersNegative: Bool
```

### `classHasResilientSuperclass`

Whether or not this class has a resilient superclass.

``` swift
var classHasResilientSuperclass: Bool
```

### `classHasOverrideTable`

Whether or not this class has an override table.

``` swift
var classHasOverrideTable: Bool
```

### `classHasVTable`

Whether or not this class has a vtable.

``` swift
var classHasVTable: Bool
```
