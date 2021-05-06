# ConformanceDescriptor

A structure that helps describe a particular conformance in Swift.
Information includes what type is being conformed to what protocol, some
flags like if the conformance is retroactive, has conditional requirements,
etc.

``` swift
public struct ConformanceDescriptor: LayoutWrapper 
```

ABI Stability: Stable since the following

``` 
| macOS | iOS/tvOS | watchOS | Linux | Windows |
|-------|----------|---------|-------|---------|
| 10.14 | 12.2     | 5.2     | NA    | NA      |
```

## Inheritance

[`LayoutWrapper`](./LayoutWrapper)

## Properties

### `flags`

The specific flags that describe this conformance descriptor.

``` swift
public var flags: Flags 
```

### `` `protocol` ``

The protocol that this type conforms to.

``` swift
public var `protocol`: ProtocolDescriptor 
```

### `contextDescriptor`

The context descriptor of the type being conformed.

``` swift
public var contextDescriptor: TypeContextDescriptor? 
```

### `objcClass`

<dl>
<dt><code>canImport(ObjectiveC)</code></dt>
<dd>

``` swift
public var objcClass: ObjCClassWrapperMetadata? 
```

</dd>
</dl>

### `witnessTablePattern`

The witness table pattern is a base witness table that this conformance
can base actual witness tables off of. In the case that this conformance
does not have a generic witness table (flags.hasGenericWitnessTable), this
witness table pattern is actually the real witness table.

``` swift
public var witnessTablePattern: WitnessTable 
```
