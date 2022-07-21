## Arguments
Adding a Unique Item is done through one function: UniqueItemsAPI.AddCharacterItem(). It accepts a single argument, a table, which should contain the following variables to be executed correctly. Anything marked with a star (*) is optional, but at least one is required, EXCEPT for the "Disabled" setting which is entirely optional.

* PlayerType `number`: The PlayerType of the character
* ItemID `CollectibleType`: Collectible ID of the item you want to give a unique sprite to for your character
* *ItemSprite `string`: File path to your unique sprite
* *CostumeSpritePath `string`: File path to an edited spritesheet of the item's costume
* *NullCostume `number`: The ID of a null costume that is applied to your character if it has the item, and removed when it loses it.
* *DisabledOnFirstLoad `boolean`: Choose whether the familiar should start disabled or not when first saved into the API. This will only be applied if there is no save data already made for your mod's Unique Item. This is namely useful for character mods to add Unique Items of their own but don't want them a part of the character's experience

***

## Examples
Several examples of this in use. These aren't 100% practical and shouldn't be copied 1:1, these are simply to demonstrate how the function can be used:
```Lua
UniqueItemsAPI.AddCharacterItem({
    PlayerType = PlayerType.PLAYER_ISAAC,
    ItemID = CollectibleType.COLLECTIBLE_MR_DOLLY,
    ItemSprite = "gfx_myuniquedollys/0_MrDolly.png",
    CostumeSpritePath = "gfx/myuniquedollys/costume/0_MrDolly.png",
    NullCostume = Isaac.GetCostumeIdByPath("gfx/myuniquedollys/costume/gaming_headgear.anm2")
})

UniqueItemsAPI.AddCharacterItem({
    PlayerType = Isaac.GetPlayerTypeByName("My Character", false),
    ItemID = CollectibleType.COLLECTIBLE_SAD_ONION,
    ItemSprite = "gfx_cryingemojisadonion/MyCharacter_SadOnion.png"
})

UniqueItemsAPI.AddCharacterItem({
    PlayerType.PLAYER_EDEN,
    ItemID = CollectibleType.COLLECTIBLE_3_DOLLAR_BILL,
    CostumeSpritePath = "gfx_edenisgay/costume_gaypeople.png"
})
```

***

## Tips
For an example of your typical Unique Item mod that adds a sprite for every character, the following is a nice example of efficient code for this:
```Lua
local yumHeartPath = "gfx_uniqueyumheart/collectibles_yumheart_"

for playerType = 0, PlayerType.NUM_PLAYER_TYPES - 1 do
    UniqueItemsAPI.AddCharacterItem({
        PlayerType = playerType,
        ItemID = CollectibleType.COLLECTIBLE_YUM_HEART,
        ItemSprite = yumHeartPath .. playerType .. ".png"
    })
end
```
This will loop through every PlayerType and attach the number inside your ItemSprite file path, so it auto-assigns the correct sprite. This method won't work for modded characters, of course, as their PlayerTypes are non-static, meaning its always changing depending on how many mods add a modded character.

If you'd like to add specific character exceptions to your loop, a great way of doing so is a Map (using unique keys on a table to help correspond an integer or string to a value) and a Ternary Operator (an if statement but directly when you assign something to a variable).
```Lua
local NO_COSTUME_MAP = {
    [PlayerType.PLAYER_FORGOTTEN] = true,
    [PlayerType.PLAYER_KEEPER] = true,
    [PlayerType.PLAYER_FORGOTTEN_B] = true,
    [PlayerType.PLAYER_KEEPER_B] = true
}

local yumHeartPath = "gfx_uniqueyumheart/"

for playerType = 0, PlayerType.NUM_PLAYER_TYPES - 1 do
    UniqueItemsAPI.AddCharacterItem({
        PlayerType = playerType,
        ItemID = CollectibleType.COLLECTIBLE_YUM_HEART,
        ItemSprite = yumHeartPath .. "collectibles_yumheart_" .. playerType .. ".png",
        CostumeSpritePath = NO_COSTUME_MAP[playerType] and nil or yumHeartPath .. "costumes/costume_yumheart_" .. playerType .. ".png"
    })
end