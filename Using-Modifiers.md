Things get a little more tricky from here on, so bare with me as I do my best to explain this all in a way to understand it.

## Arguments
Modifiers are great ways to interact with a Unique Object and change its properties for any reason you may have, especially if you plan on making multiple different sprites for the same character. The structure for modifiers here is built very similarly to how External Item Descriptions (EID) handles modifiers, and all three modifier functions accept the same three arguments. However, the most important piece of all these modifiers is a table containing the same parameters from when you called the respective AddCharacterItem/Familiar/Knife function. Let's call it the Unique Item/Familiar/Knife Parameters respectively. Below are extra parameters included with the other parameters. Anything marked with a star (*) may not always be available, and as such may return nil.

**Additional Unique Object Parameters**
* *Player `EntityPlayer`: The player that corresponds to the current Unique Object
* ModName `string`: Name of the mod that corresponds to the current Unique Object
* Disabled `boolean`: Replaces "DisableOnFirstLoad", however will always return false

***

## Creating your Modifier

All three modifier functions share the same arguments. For the two arguments that are functions, create a local function that has one parameter. This will contain the table with your Unique Item/Familiar/Knife parameters to use for detection or manipulation of data.

**UniqueItemsAPI.AddItemModifier, UniqueItemsAPI.AddFamiliarModifiers, UniqueItemsAPI.AddKnifeModifier**
* Modifier Name `string`: The name of your modifier to differentiate it from other modifiers
* Condition function `function`: The function to determine if the modifier should activate or not. Passes one variable; a table with the respective Unique Object Parameters. Return 'true' to activate your modifier callback.
* Callback function `function`: The function to manipulate the Unique Object Parameters. Passes one variable; a table with the respective Unique Object Parameters. Return the object to save your modifications.

***

## Example
This may be a little tough to follow, so here's an example of it in use.

```Lua
--Returning any variable will stop the rest of the function from running, so a "return false" can be placed at the bottom if it hasn't already returned "true"
local function IsMyDeleted(itemParams)
    if itemParams.ModName == "Gouchnox's Birthrights"
    and itemParams.PlayerType == Isaac.GetPlayerTypeByName("Deleted", false)
    and itemParams.ItemID == CollectibleType.COLLECTIBLE_BIRTHRIGHT then
        return true
    end
    return false
end

local function DeletedBirthrightForms(itemParams)
    itemParams.ItemSprite = string.gsub(itemParams.ItemSprite, "birthright.png", "birthright_" .. theDeletedMode .. ".png")
    return itemParams
end

UniqueItemsAPI.AddItemModifier("THE DELETED Birthright Forms", IsMyDeleted, DeletedBirthrightForms)
```

***

## Removing Modifiers
Removing a modifier is extremely simple. Use UniqueItemsAPI.RemoveItem/Familiar/KnifeModifier respectively, which accepts a single string argument. Input the name of your modifier to remove it.

```Lua
UniqueItemsAPI.RemoveItemModifier("THE DELETED Birthright Forms")
```