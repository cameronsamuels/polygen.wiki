`PolyGen.setContext()` is a method used for setting the value of `PolyGen.context` to the conext of `PolyGen.canvas`.

# Usage

This is used to easily set the context object without having to call the equivalent `PolyGen.context = PolyGen.canvas.getContext('2d')` method.

#### Example

``` javascript
PolyGen.setContext(); //sets the context to the 2d context of the canvas
```

# Parameters

#### context type _as string_ - determines if the context is 2d or 3d

`2d`: **_Default_** - The context will be 2 dimensional.

`3d`: The context will be 3 dimensional.

# Compatibility
This method was released in [v2.0](v2.0).