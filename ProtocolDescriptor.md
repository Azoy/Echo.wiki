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

[`ContextDescriptor`](./ContextDescriptor), [`LayoutWrapper`](./LayoutWrapper)

## Properties

### `ptr`

Backing context descriptor pointer.

``` swift
public let ptr: UnsafeRawPointer
```

### `protocolFlags`

The specific flags that describe a protocol descriptor.

``` swift
public var protocolFlags: Flags 
```

### `name`

The name of this protocol.

``` swift
public var name: String 
```

### `numRequirementsInSignature`

The number of generic requirements in this protocol's signature.

``` swift
public var numRequirementsInSignature: Int 
```

### `numRequirements`

The number of protocol requirements this protocol defines.

``` swift
public var numRequirements: Int 
```

### `associatedTypeNames`

A string of all associatedtype names.

``` swift
public var associatedTypeNames: String 
```

### `requirementSignature`

An array of all the generic requirements in this protocol's signature.

``` swift
public var requirementSignature: [GenericRequirementDescriptor] 
```

### `requirements`

An array of all the protocol requirements this protocol defines.

``` swift
public var requirements: [ProtocolRequirement] 
```
