`PolyGen.getContext()` returns the context of `PolyGen.canvas`.

## Usage

It is used for easily receiving the context object without having to call the equivalent `PolyGen.canvas.getContext('2d')`. 

Set `PolyGen.context` using `PolyGen.context()` when `PolyGen.canvas` is defined:

``` javascript
PolyGen.context = PolyGen.getContext()
```

## Parameters

#### **context type** *as string*
Determines whether the context is `'2d'` or `'3d'`. It will be `'2d'` when it is `undefined`.