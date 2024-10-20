## Registering mods/packs and characters
Before you start adding your unique objects, it's important to know about RegisterMod and RegisterCharacter

### UniqueItemsAPI.RegisterMod(`string` modName)

Whenever this function is called, the API updates a variable that keeps track of the last registered mod's name. Any Unique Objects added from then on are packaged under that mod's name.

- `modName`: The name of the mod/pack you want to put your Unique Objects under

### UniqueItemsAPI.RegisterCharacter(`string` characterName, `boolean` isTainted, `string?` displayName)

For registering modded characters. Treat this as you would with Isaac.GetPlayerTypeByName().

- `characterName`: Name of the modded character as they appear in players.xml
- `isTainted`: Set to true if this is a tainted character belonging to a normal character
- `displayName`: Optional. Will be the name that is displayed in Mod Config Menu for this character

## Adding a Unique Object
Adding a Unique Object is done through a function and a callback:

### UniqueItemsAPI.AssignUniqueObject(`table` params, `UniqueObjectType` objectType)

- `params`: A table to which you would insert variables into for your object's parameters. See below:
  - PlayerType `number`: **Required**. PlayerType of the character
  - ObjectID `number`: **Required**. ID of the object you want to give a unique sprite to for your character. This would be your CollectibleType, FamiliarVariant, or KnifeVariant.
  - SpritePath `table`: A key-value table of integer to string. The integer being the layer of the sprite's anm2 to replace, the string being the full path to the png file.
  - Anm2 `string`: File path to the anm2 you wish to override the sprite with.
  - NullCostume `integer`: The ID of a null costume that is applied to your character if it has the item, and removed when it loses it.
  - DisabledByDefault `boolean`: Choose whether the object should start disabled or not when first saved into the API. This will only be applied if there is no save data already made for your mod's Unique Item.
  - CostumeSpritePath `string`: **(Collectibles only).** File path to an edited spritesheet of the item's costume. This can only work for single-layer costumes as the only available method of replacing costume sprites is bugged to replace all layers, regardless of specification.
  - SwordProjectile `table`: **(Spirit Sword only)**. Table to contain any of two variables: Beam or Splash. Both should hold file paths to either png or anm2 files (API will automatically detect which one the string ends in). Beam will replace the sprite of the beam that is shot forward, Splash replacing the tear splash of the beam.
  - GlobalMod `boolean`: If set to true, do not specify PlayerType. This will apply your Unique Object to every available/registered character.
- `objectType`: To specify whether this is for a Collectible, Familiar, or Knife, use the enum `UniqueItemsAPI.ObjectType` followed by `.COLLECTIBLE`, `.FAMILIAR`, or `.KNIFE`.
***

### UniqueItemsAPI.Callbacks.LOAD_UNIQUE_ITEMS - function(): void

This callback does not have any arguments or do anything if given a return value. The purpose of this is to allow mod data to be maintained upon using the luamod command. It runs when save data for the mod is loaded, and only once, unless the api mod itself is luamodded. You can either put your code in this callback or in the scope of the lua file, either works fine.

## Examples
Below are several examples of using the API properly.
```Lua
if not UniqueItemsAPI then return end
UniqueItemsAPI.RegisterMod("Stewartisme's Custom Dollys")
UniqueItemsAPI.RegisterMod("My Character", false)

UniqueItemsAPI.AssignUniqueObject({
    PlayerType = PlayerType.PLAYER_ISAAC,
    ObjectID = CollectibleType.COLLECTIBLE_MR_DOLLY,
    SpritePath = {"gfx_myuniquedollys/0_MrDolly.png"}, --Works right away since the collectilble sprite is located on layer 1 for pedestals.
    CostumeSpritePath = "gfx_myuniquedollys/costume/0_MrDolly.png",
    NullCostume = Isaac.GetCostumeIdByPath("gfx/myuniquedollys/costume/gaming_headgear.anm2")
}, UniqueItemsAPI.ItemType.COLLECTIBLE)

UniqueItemsAPI.RegisterMod("Sanio's Sad Bois")
UniqueItemsAPI.AssignUniqueObject({
    PlayerType = Isaac.GetPlayerTypeByName("My Character", false),
    ObjectID = CollectibleType.COLLECTIBLE_SAD_ONION,
    SpritePath = {"gfx_cryingemojisadonion/MyCharacter_SadOnion.png"}
}, UniqueItemsAPI.ItemType.COLLECTIBLE)

UniqueItemsAPI.RegisterMod("Unique Gender Bill")
UniqueItemsAPI.AssignUniqueObject({
    PlayerType.PLAYER_EDEN,
    ObjectID = CollectibleType.COLLECTIBLE_3_DOLLAR_BILL,
    CostumeSpritePath = "gfx_genderbill/costume_eden_gender.png"
}, UniqueItemsAPI.ItemType.COLLECTIBLE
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
        ItemSprite = {yumHeartPath .. playerType .. ".png"}
    })
end
```
This will loop through every PlayerType and attach the number inside your SpritePath string, so it auto-assigns the correct sprite. This method won't work for modded characters, of course, as their PlayerTypes are dynamic, meaning its always changing depending on how many modded characters there are in your game.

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
        ObjectID = CollectibleType.COLLECTIBLE_YUM_HEART,
        SpritePath = {yumHeartPath .. "collectibles_yumheart_" .. playerType .. ".png"},
        CostumeSpritePath = NO_COSTUME_MAP[playerType] and nil or yumHeartPath .. "costumes/costume_yumheart_" .. playerType .. ".png"
    })
end
```