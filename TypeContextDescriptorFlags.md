# TypeContextDescriptorFlags

The flags which describe a type's context descriptor.

``` swift
public struct TypeContextDescriptorFlags 
```

## Properties

### `bits`

Flags as represetned in bits.

``` swift
public let bits: UInt64
```

### `metadataInitKind`

The metadata initialization kind, if any.

``` swift
public var metadataInitKind: MetadataInitializationKind 
```

### `hasImportInfo`

Whether this type context has any import information.

``` swift
public var hasImportInfo: Bool 
```

### `resilientSuperclassRefKind`

The resilient superclass type reference kind.

``` swift
public var resilientSuperclassRefKind: TypeReferenceKind 
```

### `classAreImmediateMembersNegative`

Whether or not this class has any immediate members negative.

``` swift
public var classAreImmediateMembersNegative: Bool 
```

### `classHasResilientSuperclass`

Whether or not this class has a resilient superclass.

``` swift
public var classHasResilientSuperclass: Bool 
```

### `classHasOverrideTable`

Whether or not this class has an override table.

``` swift
public var classHasOverrideTable: Bool 
```

### `classHasVTable`

Whether or not this class has a vtable.

``` swift
public var classHasVTable: Bool 
```
