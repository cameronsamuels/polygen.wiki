`PolyGen.getContext()` is a method that returns the context of `PolyGen.canvas`.

## Usage
This is used to easily receive the context object without having to call the equivalent `PolyGen.canvas.getContext()` method. 

#### Setting `PolyGen.context`

``` javascript
PolyGen.canvas = document.querySelector('canvas'); //set the canvas element to the first canvas element on the page
PolyGen.context = PolyGen.getContext(); //set the PolyGEN context to the 2d context of the canvas
```

#### Using the context directly

``` javascript
PolyGen.getContext().save();
PolyGen.getContext().rotate(1.5708);
PolyGen.getContext().restore();
...
```

## Parameters

#### context type _as string_

Determines whether the context is 2d or 3d.

`'2d'` **_Default_**: The context will be 2 dimensional.

`'3d'`: The context will be 3 dimensional.