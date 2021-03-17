# MethodOverrideDescriptor

A method override descriptor describes the method being overriden from what
class.

``` swift
public struct MethodOverrideDescriptor: LayoutWrapper
```

## Inheritance

`LayoutWrapper`

## Properties

### `` `class` ``

The class containing the base method.

``` swift
var `class`: ContextDescriptor
```

### `method`

The base method descriptor.

``` swift
var method: MethodDescriptor
```
