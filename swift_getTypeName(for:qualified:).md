# swift\_getTypeName(for:qualified:)

Gets the types name, either qualified (full name representation), or non
qualified (just the type name).

``` swift
public func swift_getTypeName(
  for type: Any.Type,
  qualified: Bool
) -> String 
```

## Parameters

  - type: Type to get the name of.
  - qualified: Whether or not this name should be qualified.

## Returns

A string who contains the name of the type.

# swift\_getTypeName(for:qualified:)

Gets the types name, either qualified (full name representation), or non
qualified (just the type name).

``` swift
public func swift_getTypeName(
  for metadata: Metadata,
  qualified: Bool
) -> String 
```

## Parameters

  - metadata: Type metadata to get the name of.
  - qualified: Whether or not this name should be qualified.

## Returns

A string who contains the name of the type metadata.
