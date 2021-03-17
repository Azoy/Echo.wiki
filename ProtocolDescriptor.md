# ProtocolDescriptor

A protocol descriptor that describes some protocol context.

``` swift
public struct ProtocolDescriptor: ContextDescriptor, LayoutWrapper
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

[`ContextDescriptor`](./ContextDescriptor), `LayoutWrapper`

## Properties

### `ptr`

Backing context descriptor pointer.

``` swift
let ptr: UnsafeRawPointer
```

### `protocolFlags`

The specific flags that describe a protocol descriptor.

``` swift
var protocolFlags: Flags
```

### `name`

The name of this protocol.

``` swift
var name: String
```

### `numRequirementsInSignature`

The number of generic requirements in this protocol's signature.

``` swift
var numRequirementsInSignature: Int
```

### `numRequirements`

The number of protocol requirements this protocol defines.

``` swift
var numRequirements: Int
```

### `associatedTypeNames`

A string of all associatedtype names.

``` swift
var associatedTypeNames: String
```

### `requirementSignature`

An array of all the generic requirements in this protocol's signature.

``` swift
var requirementSignature: [GenericRequirementDescriptor]
```

### `requirements`

An array of all the protocol requirements this protocol defines.

``` swift
var requirements: [ProtocolRequirement]
```
