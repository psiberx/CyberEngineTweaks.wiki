## Script API

- All game classes are directly accessible by name. For example, `entEntityId`, `PlayerPuppet`.
- All game enums are directly accessible by name. For example, `gamedataStatType.BaseDamage`, `gameGameVersion.Current`.
- Classes can also be accessed by their aliases from redscript. For example, `WeaponObject` instead of `gameweaponObject`.
- Classes have the conventional `.new()` constructor. For example, `MappinData.new()`.
- A constructor can take an array of properties to create and initialize an object in a single statement. For example, `EntityID.new({ hash = 12345 })`.
- Static methods are accessible from classes using the dot. For example, `ScriptedPuppet.IsDefeated(npc)`.
- A static method can be called from an instance if the first parameter is of the same type. For example, `vec4:Length()` instead of `Vector4.Length(vec4)`.
- The overloaded function is resolved based on passed parameters when called by its short name. For example, `StatusEffectHelper.HasStatusEffect(target, gamedataStatusEffectType.Overheat)`.
- An object can be constructed implicitly by passing array of properties. For example, `Game.FindEntityByID({ hash = 1 })`.
- Basic `Variant` type support. `ToVariant()` and `FromVariant()` are only applicable to classes.
- New `Game.GetSystemRequestsHandler()` alias as an alternative to singleton version.

## Changes and fixes
- The `GetMod()` is only available after `onInit` as there is no guarantee that the required mod will be loaded before this event.
- Types and functions that rely on RTTI are only available after `onInit` event to prevent some unwanted crashes and unexpected behavior.
- Optional function parameters are required now to prevent more unexpected crashes. 
  * Passing nulls for optional parameters was causing a lot of crashes. Users are forced to pass an actual value anyway. So it's better to require the value explicitly until optional parameters are fully implemented.
- Fixed `DumpType("Type")` returning empty result.
- Fixed crash when accessing properties of invalid `Enum`, eg. `Enum.new('', '').value`.
- Fixed crash when setting an incompatible value for an object property.
- Fixed crash when calling function with out parameters of `Enum`, `CName` or `TweakDBID` type.
- Fixed memory leaks when passing strong or weak references to the function. 
  * Each function call incremented ref count by one permanently.
- Fixed memory leaks when invalid parameters passed to the function.
  * The LuaRED converter was failing silently without calling the `ResetAllocator` if parameter is of primitive type and passed value is not compatible.
- Fixed memory leaks for function results and out parameters of certain types.
- Fixed memory leaks when creating new objects.
- Fixed memory leaks when setting object properties.
- Added workaround to avoid excessive memory consumption when setting properties for the objects of certain types.
- Reverted `Override()` to the previous behavior so when the handler fails, the original game function is not called. 

## Internals
- Global fallback table is used now for all mod environments. No need to whitelist what's defined there.
- Aliases like `Game['GetPlayer'] = Game['GetPlayer;GameInstance']` aren't needed in `autoexec.lua`. All global and class functions are automatically resolved by short name now.
- Added implicit class to strong reference conversion.
