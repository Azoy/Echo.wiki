# Metadata

Metadata refers to the Swift metadata records in a given binary. All
metadata records include a value witness table, which describe how to
properly copy, destroy, etc. the memory of a type, along with a given
"kind".

``` swift
public protocol Metadata
```

## Requirements

### ptr

Backing metadata pointer.

``` swift
var ptr: UnsafeRawPointer
```
