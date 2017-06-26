`PolyGen.setContext()` is a method used for setting the value of `PolyGen.context` to the conext of `PolyGen.canvas`.

## Usage

It is used for easily setting the context object without having do the equivalent `PolyGen.context = PolyGen.canvas.getContext('2d')`. You have to call `PolyGen.setContext()` to set it.

## Parameters

The only parameter is the type of context as a string. The two values it could be is `'2d'` or `'3d'`. It will be `'2d'` when it is undefined.