## Recommendations
It's highly recommended to follow the following presets before writing code for the API:
* Create a uniquely-named folder anywhere inside your mod folder to store your sprites in. This ensures that only your mod would have the file path that'll be called upon.
* Name your folders with PlayerType numbers in mind as opposed to the names of the characters. This gives a very convenient setup to add all your desired characters into the API with very little code. For example, "0_MrDolly.png" or "MrDolly_0.png" would represent the Unique Mr. Dolly sprite for Isaac, "1_MrDolly.png" or "MrDolly_1.png" for Magdalene, etc. Name them however you wish as long as the PlayerType numbers are included.

***

## Registering things

The API adds a global that you'll use to call all API functions, named "UniqueItemsAPI". Add a check to see that the global variable exists before proceeding with any code, or else your mod will error at that point. All functions that are mentioned in further pages are to be prefixed with "UniqueItemsAPI." to be called upon correctly.
```Lua
if UniqueItemsAPI then
    --code
end
```

Afterwards, the mod requires that you register your mod's name, and optionally registering modded characters if you plan to support them.
```Lua
UniqueItemsAPI.RegisterMod("Stewartisme's Mr Dolly's")
UniqueItemsAPI.RegisterCharacter("Eevee", false)
```
When adding your Unique Object, it will be automatically assigned under the name provided in the last UniqueItemsAPI.RegisterMod function you called. Therefore, you can't just call this function multiple times one after another, you must provide the data you wish to assign to each mod name before calling the function again. It's also displayed in the Mod Config Menu, so be sure it's recognizable and distinct from other mods.

Modded characters, however, can be called in succession as long as it's registered before you assign a Unique Object to them. It follows the same arguments as Isaac.GetPlayerTypeByName(), with a string for the character's name and a boolean for it's a Tainted variant or not. Remember that **you do not have to call RegisterCharacter for vanilla characters**