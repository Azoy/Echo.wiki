# BoxPair

A box pair is the pair of heap object + value within said heap object.
When you allocate a new box, you're given a pointer to the heap object
along with a pointer to the value inside the heap object.

``` swift
public struct BoxPair 
```

## Properties

### `heapObj`

A pointer to the allocated heap object.

``` swift
public let heapObj: UnsafePointer<HeapObject>
```

### `buffer`

A pointer to the value inside the heap object.

``` swift
public let buffer: UnsafeRawPointer
```
