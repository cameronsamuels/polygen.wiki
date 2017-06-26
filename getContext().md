`PolyGen.getContext()` returns the context of `PolyGen.canvas`.

## Usage

It is used for easily receiving the context object without having to call the equivalent `PolyGen.canvas.getContext()`. 

#### Set `PolyGen.context` using `PolyGen.context()` when `PolyGen.canvas` is defined:

``` javascript
PolyGen.context = PolyGen.getContext();
```

## Parameters

#### context type _as string_

Determines whether the context is 2d or 3d.

`'2d'` **_Default_**: The context will be 2 dimensional.

`'3d'`: The context will be 3 dimensional.