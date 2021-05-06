# MetadataKind

A discriminator that determines what type of metadata this is.

``` swift
public enum MetadataKind: Int 
```

## Inheritance

`Int`

## Enumeration Cases

### `` `class` ``

``` swift
case `class` = 0
```

### `` `struct` ``

``` swift
case `struct` = 512
```

### `` `enum` ``

``` swift
case `enum` = 513
```

### `optional`

``` swift
case optional = 514
```

### `foreignClass`

``` swift
case foreignClass = 515
```

### `opaque`

``` swift
case opaque = 768
```

### `tuple`

``` swift
case tuple = 769
```

### `function`

``` swift
case function = 770
```

### `existential`

``` swift
case existential = 771
```

### `metatype`

``` swift
case metatype = 772
```

### `objcClassWrapper`

``` swift
case objcClassWrapper = 773
```

### `existentialMetatype`

``` swift
case existentialMetatype = 774
```

### `heapLocalVariable`

``` swift
case heapLocalVariable = 1024
```

### `heapGenericLocalVariable`

``` swift
case heapGenericLocalVariable = 1280
```

### `errorObject`

``` swift
case errorObject = 1281
```
