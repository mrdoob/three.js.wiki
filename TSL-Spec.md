# Three.js Shading Language (WIP)

## Constants and explicit conversions

Input functions can be used to create contants and do explicit conversions.
### Conversions are also performed automatically if the output and input are of different types.

| Common functions | Returns a constant or convertion of type: |
| ------------- | ------------- |
| `float( node \| number )` | `float` |
| `int( node \| number )` | `int` |
| `uint( node \| number )` | `uint` |
| `bool( node \| value )` | `boolean` |
| `color( node \| hex \| r,g,b )` | `color` |
| `vec2( node \| Vector2 \| x,y )` | `vec2` |
| `vec3( node \| Vector3 \| x,y,z )` | `vec3` |
| `vec4( node \| Vector4 \| x,y,z,w )` | `vec4` |
| `mat2( node \| a,b,c,d \| Matrix2 )` | `mat2` |
| `mat3( node \| a,b,c,d,e,f,g,h,i \| Matrix3 )` | `mat3` |
| `mat4( node \| a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p \| Matrix4 )` | `mat4` |

| Advanced function | Returns a constant or convertion of type: |
| ------------- | ------------- |
| `ivec2( node \| x,y )` | `ivec2` |
| `ivec3( node \| x,y,z )` | `ivec3` |
| `ivec4( node \| x,y,z,w )` | `ivec4` |
| `uvec2( node \| x,y )` | `uvec2` |
| `uvec3( node \| x,y,z )` | `uvec3` |
| `uvec4( node \| x,y,z,w )` | `uvec4` |
| `bvec2( node \| x,y )` | `bvec2` |
| `bvec3( node \| x,y,z )` | `bvec3` |
| `bvec4( node \| x,y,z,w )` | `bvec4` |
| `imat2( node \| a,b,c,d \| Matrix2 )` | `imat2` |
| `imat3( node \| a,b,c,d,e,f,g,h,i \| Matrix3 )` | `imat3` |
| `imat4( node \| a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p \| Matrix4 )` | `imat4` |
| `umat2( node \| a,b,c,d \| Matrix2 )` | `umat2` |
| `umat3( node \| a,b,c,d,e,f,g,h,i \| Matrix3 )` | `umat3` |
| `umat4( node \| a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p \| Matrix4 )` | `umat4` |
| `bmat2( node \| a,b,c,d \| Matrix2 )` | `bmat2` |
| `bmat3( node \| a,b,c,d,e,f,g,h,i \| Matrix3 )` | `bmat3` |
| `bmat4( node \| a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p \| Matrix4 )` | `bmat4` |


### `varying( node, name = null )`

Let's suppose you want to optimize some calculation in the `vertex stage` but are using it in a slot like `material.colorNode`.

For example:

```js
// multiplication will be executed in vertex stage
const normalView = varying( modelNormalMatrix.mul( normalLocal ) );

// normalize will be executed in fragment stage
// because .colorNode is a fragment stage slot as default
material.colorNode = normalView.normalize();
```

The first parameter of `varying` `modelNormalMatrix.mul( normalLocal )` will be executed in `vertex stage`, and the return from `varying()` will be a `varying` as we are used in WGSL/GLSL, this can optimize extra calculations in the `fragment stage`. The second parameter allows you to add a custom name to `varying`.

If `varying()` is added only to `.positionNode`, it will only return a simple variable and varying will not be created.

### `.toVar( name = null )`

Will create a variable.

The first parameter is used to add a name to it, otherwise the node system will name it automatically, it can be useful in debugging or access using `wgslFn`.