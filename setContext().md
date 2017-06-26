`PolyGen.setContext()` is a method used for setting the value of `PolyGen.context` to the conext of `PolyGen.canvas`.

# Usage

This is used to easily set the context object without having to call the equivalent `PolyGen.context = PolyGen.canvas.getContext('2d')` method.

#### Example

``` javascript
PolyGen.setContext(); //sets the context to the 2d context of the canvas
...

# Parameters

The only parameter is the type of context as a string. The two values it could be is `'2d'` or `'3d'`. It will be `'2d'` when it is undefined.