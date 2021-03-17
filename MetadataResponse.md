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
let type: Any.Type
```

### `metadata`

The metadata requested.

``` swift
var metadata: Metadata
```

### `state`

The metadata state of the returned metadata record.

``` swift
var state: MetadataState
```
