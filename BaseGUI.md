#### BACK > [Scripting API](https://github.com/dead-folk/advanced-shading/wiki/Scripting-API)
---

The base abstract shader for **ShaderGUI** used in Advanced Shading. This class handles the default foldouts, drawing **Surface Options** and **Advanced Options**, and setting common material keywords.

## Public Enumerations

**BlendMode** (Alpha, Premultiply, Additive, Multiply) - Blend mode enumeration for shaders.

**SurfaceType** (Opaque, Transparent) - Surface type enumeration for shaders.

**WorkflowMode** (Specular, Metallic) - Workflow mode (specular/metallic) enumeration for shaders.

**RenderFace** (Front, Back, Both) - Culling enumeration for shaders.

## Public Methods

### GetProperties
_return void_

Get MaterialProperty fields during OnGUI call.

| Argument        | Type               | Description                                                    |
|-----------------|--------------------|----------------------------------------------------------------|
| properties      | MaterialProperty[] | >MaterialProperty array to access.                             |

### DrawSurfaceInputs
_return void_

Draw MaterialProperty fields within the `Surface Inputs` foldout.

| Argument        | Type           | Description                                                    |
|-----------------|----------------|----------------------------------------------------------------|
| materialEditor  | MaterialEditor | MaterialEditor currently drawing.                              |

### DrawCustom
_return void_

Draw custom GUI after all foldouts.

| Argument        | Type           | Description                                                    |
|-----------------|----------------|----------------------------------------------------------------|
| materialEditor  | MaterialEditor | MaterialEditor currently drawing.                              |

### SetMaterialKeywords
_return Decal_

Set Material keywords when changes are made during OnGUI call.

| Argument        | Type      | Description                                                    |
|-----------------|-----------|----------------------------------------------------------------|
| material        | Material  | Material target of current MaterialEditor.                     |