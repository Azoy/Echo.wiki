# MetadataResponse

A metadata response is the return type for some runtime functions that
either produce metadata or check it.

``` swift
public struct MetadataResponse 
```

## Properties

### `type`

The type for the metadata requested.

``` swift
public let type: Any.Type
```

### `metadata`

The metadata requested.

``` swift
public var metadata: Metadata 
```

### `state`

The metadata state of the returned metadata record.

``` swift
public var state: MetadataState 
```
