# reflectStruct(\_:)

The main entry point to grab a `struct`'s metadata from some metatype that
represents a `struct`.

``` swift
public func reflectStruct(_ type: Any.Type) -> StructMetadata? 
```

## Parameters

  - type: Metatype to get struct metadata from.

## Returns

`StructMetadata` for the given metatype.

# reflectStruct(\_:)

The main entry point to grab a `struct`'s metadata from some instance.

``` swift
public func reflectStruct(_ instance: Any) -> StructMetadata? 
```

## Parameters

  - instance: Any instance value of a `struct` to get metadata from.

## Returns

`StructMetadata` for the given instance.
