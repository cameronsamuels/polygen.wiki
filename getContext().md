`PolyGen.getContext()` returns the context of `PolyGen.canvas`.

## Usage

It is used for easily receiving the context object without having to call the equivalent `PolyGen.canvas.getContext('2d')`. It can be used for setting `PolyGen.context` by doing `PolyGen.context = PolyGen.getContext()` when `PolyGen.canvas` is defined.

## Parameters

The only parameter is the type of context as a string. The two values it could be is `'2d'` or `'3d'`. It will be `'2d'` when it is undefined.