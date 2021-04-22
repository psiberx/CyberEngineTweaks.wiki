![CET Lua in VS Code](https://siberx.dev/cp2077-cet-dev/cet-vscode-demo-115.gif)

## Installation

1. Download and extract the [CET Lua Lib](https://siberx.dev/cp2077-cet-dev/cet-lua-lib.zip).
2. Install the [Lua by sumneko](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) extension.
3. Add next settings to the `.vscode\settings.json` or in the Settings in the VS Code:  
    ```json
    {
        "Lua.runtime.version": "LuaJIT",
        "Lua.workspace.preloadFileSize": 15360,
        "Lua.workspace.library": [
            "c:\\path\\to\\cet-lua-lib"
        ]
    }
    ```
4. On first use it takes a couple of minutes to parse and cache all definitions.  
Unfortunatelly there is no visual indication of this process.  
When it's done the code assistance will be more responsive.

## Features

- Code completion for all built-in Cyber Engine Tweaks and game types and functions (except ImGui)
- Type resolving for `Game.GetScriptableSystemsContainer():Get("Type")` and `NewObject("Type")` 
- Contextual suggestions for defaults and predefined sets of values

## Annotations

#### Callback parameters 

You can specify the type of the parameters with `@param` annotation. It's very handy for `Observe` and `Override`:

```lua
---@param request PerformFastTravelRequest
Observe("FastTravelSystem", "OnPerformFastTravelRequest", function(request)
    -- Now request object has type and suitable for code completion
end) 
```

#### Unresolved type

If type of some variable cannot be resolved or ambigous you can force the type with `@type` annotation: 

```lua
---@type ScriptedPuppet
local puppet
```

## Screenshots

![Param Annotation](https://siberx.dev/cp2077-cet-dev/cet-vscode-param.png)

![Generic Resolving](https://siberx.dev/cp2077-cet-dev/cet-vscode-generic.png)

## TODO

- Add ImGui definitions to the lib