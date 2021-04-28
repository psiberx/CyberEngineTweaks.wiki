## What's New

- All game classes are directly accessible by name. For example, `entEntityId`, `PlayerPuppet`.
- All game enums are directly accessible by name. For example, `gamedataStatType.BaseDamage`, `gameGameVersion.Current`.
- Classes can also be accessed by their aliases from redscript. For example, `gameweaponObject` can be used as `WeaponObject`.
- Classes have the conventional `.new()` constructor. For example, `MappinData.new()`.
- A constructor can take properties to create and initialize an object in a single statement. For example, `EntityID.new({ hash = 12345 })`.
- Static methods are accessible from classes using the dot. For example, `ScriptedPuppet.IsDefeated(npc)`.
- A static method can be called from an instance if the first parameter is of the same type. For example, `vec4:Length()` instead of `Vector4.Length(vec4)`.
- Overloaded function can be called without specifying the full name with parameter types. 
- An object can be constructed implicitly by passing table of properties to the function. For example, `Game.FindEntityByID({ hash = 12345 })`.

## Backward Compatibility

There are no breaking changes. All existing mods should work on the new version without modifications.

## Redscript Similarity

The new API allows code that is also valid redscript or very close to its redscript counterpart. 
Thus, it simplifies the research and the transition to / from the redscript. 

For example, this line looks exactly the same in Lua and in the redscript:
```lua
RPGManager.CreateStatModifier(gamedataStatType.BaseDamage, gameStatModifierType.Additive, 50)
```

## Examples

#### Consctructing objects

Current API:

```lua
local mappinData = NewObject("gamemappinsMappinData")
mappinData.mappinType = TweakDBID.new("Mappins.DefaultStaticMappin")
mappinData.variant = Enum.new("gamedataMappinVariant", "FastTravelVariant")
mappinData.visibleThroughWalls = true
```

New API using direct types and default constructor:

```lua
local mappinData = MappinData.new()
mappinData.mappinType = "Mappins.DefaultStaticMappin"
mappinData.variant = gamedataMappinVariant.FastTravelVariant
mappinData.visibleThroughWalls = true
```

New API using constructor with initialization:

```lua
local mappinData = MappinData.new({
    mappinType = "Mappins.DefaultStaticMappin",
    variant = gamedataMappinVariant.FastTravelVariant,
    visibleThroughWalls = true,
})
```

#### Implicit consctructor

Current API:

```lua
function getStash()
    local stashId = NewObject("entEntityID")
    stashId.hash = 16570246047455160070ULL

    return Game.FindEntityByID(stashId)
end
```

New API:

```lua
function getStash()
    return Game.FindEntityByID({ hash = 16570246047455160070ULL })
end 
```

#### Scripted static call

Current API:

```lua
Game["PreventionSystem::ShowMessage;GameInstanceStringFloat"]("Message", 5.0)
```

New API:

```lua
PreventionSystem.ShowMessage("Message", 5.0)
```

#### Shorthand static call

Current API:

```lua
Observe("PlayerPuppet", "OnAction", function(action)
    -- Option 1 --
    print(GetSingleton("gameinputScriptListenerAction"):GetName(action))
    -- Option 2 --
    print(action:GetName(action))   
end)
```

New API:

```lua
Observe("PlayerPuppet", "OnAction", function(action)
    -- Option 1 --
    print(ListenerAction.GetName(action))
    -- Option 2 --
    print(action:GetName())   
end)
```

#### Working with enums

Current API:

```lua
print(Enum.new('gameGameVersion', 'Current') == Enum.new('gameGameVersion', 'CP77_GoldMaster'))
print(Enum.new('gameGameVersion', 'Current') == Enum.new('gameGameVersion', 'CP77_Patch_1_2_Hotfix1'))
```

New API:

```lua
print(gameGameVersion.Current == gameGameVersion.CP77_GoldMaster)
print(gameGameVersion.Current == gameGameVersion.CP77_Patch_1_2_Hotfix1)
```

## IDE Support

- [VS Code](https://github.com/psiberx/CyberEngineTweaks/wiki/VS-Code-Support)

## WIP

- Resolving overloads by the short name of the function is not yet available. If overloaded function is called by short name then the first overload will be used.
- Not every static method can be called from instance right now.
- The implicit table to object conversion is not implemented for `Vector3`, `Vector4`, `EulerAngles`, `Quaternion`.
