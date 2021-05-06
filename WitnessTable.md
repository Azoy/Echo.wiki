# WitnessTable

In its simpliest form, a witness table is simply a table of function pointers
that fulfill the requirements a protocol imposes. Witness tables instruct
exactly how a type conforms to a protocol and the functions needed to
satisy a protocol requirement.

``` swift
public struct WitnessTable: LayoutWrapper 
```

> 

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

[`LayoutWrapper`](./LayoutWrapper)

## Properties

### `conformanceDescriptor`

The conformance descriptor that describes the protocol conformance
relationship for whatever type this witness table is representing, and
the protocol that type conforms to.

``` swift
public var conformanceDescriptor: ConformanceDescriptor 
```
