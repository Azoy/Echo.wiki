# MethodOverrideDescriptor

A method override descriptor describes the method being overriden from what
class.

``` swift
public struct MethodOverrideDescriptor: LayoutWrapper 
```

## Inheritance

[`LayoutWrapper`](./LayoutWrapper)

## Properties

### `` `class` ``

The class containing the base method.

``` swift
public var `class`: ContextDescriptor 
```

### `method`

The base method descriptor.

``` swift
public var method: MethodDescriptor 
```
