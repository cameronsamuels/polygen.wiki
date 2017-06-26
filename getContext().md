`PolyGen.getContext()` is a method that returns the context of `PolyGen.canvas`.

# Usage
This is used to easily receive the context object without having to call the equivalent `PolyGen.canvas.getContext()` method. 

#### Setting `PolyGen.context`

``` javascript
PolyGen.canvas = document.querySelector('canvas'); //sets the canvas element
PolyGen.context = PolyGen.getContext(); //sets the context to the 2d context of the canvas
```

#### Using the context directly

``` javascript
PolyGen.getContext().save();
PolyGen.getContext().rotate(1.5708);
PolyGen.getContext().restore();
...
```

# Parameters

#### context type _as string_ - determines if the context is 2d or 3d

`2d`: **_Default_** - The context will be 2 dimensional.

`3d`: The context will be 3 dimensional.

# Compatibility
This method was released in [v2.0](v2.0).