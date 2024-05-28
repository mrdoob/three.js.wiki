# Three.js Shading Language (WIP)

### `varying( node, name = null )`

Let's suppose you want to optimize some calculation in the `vertex stage` but are using it in a slot like `material.colorNode`.

For example:

```js
// multiplication will be executed in vertex stage
const inVertexStage = varying( modelNormalMatrix.mul( normalLocal ) ); // normalView

// normalize will be executed in fragment stage
// because .colorNode is a fragment stage slot as default
material.colorNode = inVertexStage.normalize();
```

The first parameter of `varying( modelNormalMatrix.mul( normalLocal ) )`  will be executed in `vertex stage`, and the return from `varying()` will be a `varying` as we are used in WGSL/GLSL, this can optimize extra calculations in the `fragment stage`. The second parameter allows you to add a custom name to `varying`.

If `varying()` is added only to `.positionNode`, it will only return a simple variable and varying will not be created.

### `.toVar( name = null )`

Will create a variable.

The first parameter is used to add a name to it, otherwise the node system will name it automatically, it can be useful in debugging or access using `wgslFn`.