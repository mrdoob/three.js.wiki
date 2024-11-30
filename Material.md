| Name | Description | Type |
|--|--|--|
| `lightsNode`       | Defines the lighting calculations based on the lights used in the material. | Node  |
| `envNode`          | Represents the environment, such as reflections or global illumination.     | Node  |
| `aoNode`           | Handles ambient occlusion calculations.                                     | Node  |
| `colorNode`        | Sets the base color as a `vec4`. Defaults to `material.color * material.map` if null. | Node  |
| `normalNode`       | Represents the normal vectors for lighting calculations.                    | Node  |
| `opacityNode`      | Defines the material's opacity.                                             | Node  |
| `backdropNode`     | Specifies the background color or effect applied to the material.           | Node  |
| `backdropAlphaNode`| Controls the transparency of the background.                                | Node  |
| `alphaTestNode`    | Sets a threshold to discard pixels with low opacity.                        | Node  |
| `positionNode`     | Represents the vertex positions in 3D space.                                | Node  |
| `geometryNode`     | Provides geometric data, such as normals and tangents.                      | Node  |
| `depthNode`        | Modifies or defines depth calculations.                                     | Node  |
| `shadowPositionNode`| Manages or calculates positions for shadow mapping.                        | Node  |
| `receivedShadowNode`| Configures how the material receives shadows.                              | Node  |
| `castShadowNode`   | Configures how the material casts shadows.                                  | Node  |
| `outputNode`       | Defines the material's final output, such as rendered color.                | Node  |
| `mrtNode`          | Used for multiple render targets (MRT).                                     | Node  |
| `fragmentNode`     | Custom node for fragment shader calculations.                               | Node  |
| `vertexNode`       | Custom node for vertex shader calculations.                                 | Node  |
