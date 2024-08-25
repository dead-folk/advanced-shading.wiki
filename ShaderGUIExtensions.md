#### BACK > [Scripting API](https://github.com/dead-folk/advanced-shading/wiki/Scripting-API)
---

Various extension methods used by Advanced Shading's ShaderGUI classes.

## Public Methods

### IsSpecularWorkflow
_return bool_

Determine if current material is using specular `WorkflowMode`.

| Argument        | Type      | Description                                                    |
|-----------------|-----------|----------------------------------------------------------------|
| material        | Material  | Material to test.                                              |

### SetKeyword
_return void_

Sets `keyword` on current Material to `value`.

| Argument        | Type      | Description                                                    |
|-----------------|-----------|----------------------------------------------------------------|
| material        | Material  | Material to set keyword on.                                    |
| keyword         | string    | Keyword string to set.                                         |
| value           | bool      | Value to set keyword.                                          |