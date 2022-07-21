## Arguments

Unique Familiars and Knives share the same setup with one another, but are different from Unique Items with the available arguments. Below will list the arguments that both of these functions accept. Anything marked with a star (*) is optional.

**UniqueItemsAPI.AddCharacterFamiliar**
* PlayerType `number`: The PlayerType of the character
* FamiliarVariant `number`: The variant of a vanilla familiar
* FamiliarSprites `table` | `string`: Accepts two possible types
  * An indexed table (the keys of the table should be numbers) of strings. The strings should be filepaths to a spritesheet, and the indexed numbers represent the layer of the familiar's .anm2 file that the spritesheet will replace.
  * A string that is a filepath to a custom .anm2 file that will replace the familiar's .anm2 file
* *DisabledOnFirstLoad `boolean`: Choose whether the familiar should start disabled or not when first saved into the API

**UniqueItemsAPI.AddCharacterKnife**
* PlayerType `number`: The PlayerType of the character
* KnifeVariant `number`: The variant of a vanilla knife
* KnifeSprites `table` | `string`: Accepts two possible types
  * An indexed table (the keys of the table should be numbers) of strings. The strings should be filepaths to a spritesheet, and the indexed numbers represent the layer of the knife's .anm2 file that the spritesheet will replace.
  * A string that is a filepath to a custom .anm2 file that will replace the knife's .anm2 file
* *DisabledOnFirstLoad `boolean`: Choose whether the familiar should start disabled or not when first saved into the API
* SwordProjectile `table`: Special table used for Spirit Sword or Tech Sword's projectiles. Has two parameters.
  * Beam `string`: Filepath to either a .png or .anm2. Replaces the spritesheet with a .png or loads an .anm2 file for the sword's beam projectile. Png must use a Spirit Sword spritesheet. 
  * Splash `string`: Filepath to either a .png or .anm2. Replaces the spritesheet with a .png or loads an .anm2 file for the sword's "splash" when the beam projectile hits something. Png must use a Spirit Sword spritesheet. 

***

## Examples

Below are two examples of using the AddCharacterFamiliar function.

```Lua

UniqueItemsAPI.AddCharacterFamiliar({
    PlayerType = PlayerType.PLAYER_MAGDALENE,
    FamiliarVariant = FamiliarVariant.SISTER_MAGGY,
    FamiliarSprites = {
        [0] = "gfx_uniquemaggy/familiar_shooters_uniquemaggy.png"
    }
})

UniqueItemsAPI.AddCharacterFamiliar({
    PlayerType = PlayerType.PLAYER_LILITH,
    FamiliarVariant = FamiliarVariant.INCUBUS,
    FamiliarSprites = {
        [0] = "gfx_incubuddies/incubus_lilith.png",
        [1] = "gfx_incubuddies/incubus_lilith.png",
        [2] = "gfx_incubuddies/incubus_lilith.png"
    }
})
```
Indexes should ideally be set manually, as the first layer of an .anm2 is 0, but the first index of a Lua table is 1. This also allows you to target specific layers, it doesn't need to be in order. Be sure to check the .anm2 of the familiar or knife you're making unique and see how many layers it has, and which layer serves what purpose.

Here's an example of the AddCharacterKnife function. Keep in mind that there is no KnifeVariant enumeration available from Isaac's API, so it's recommended you also copy the provided custom-made KnifeVariant table for future use. Just be sure it stays a local variable, or a non-invasive global (Named so that it shouldn't interfere with other mods)

```Lua
local KnifeVariant = {
    MOMS_KNIFE = 0,
    BONE = 1,
    BONE_KNIFE = 2,
    JAWBONE = 3,
    BAG_OF_CRAFTING = 4,
    SUMPTORIUM = 5,
    NOTCHED_AXE = 9,
    SPIRIT_SWORD = 10,
    TECH_SWORD = 11,
}

UniqueItemsAPI.AddCharacterKnife({
    PlayerType = PlayerType.PLAYER_EVE,
    KnifeVariant = KnifeVariant.MOMS_KNIFE,
    FamiliarSprites = {
        [0] = "gfx_hotknife/thousanddegreeknife.png",
    }
})

UniqueItemsAPI.AddCharacterKnife({
    PlayerType = PlayerType.PLAYER_CAIN,
    KnifeVariant = KnifeVariant.SPIRIT_SWORD,
    FamiliarSprites = {
        [0] = "gfx_buttersword/notgold_spiritsword.png",
        [1] = "gfx_buttersword/notgold_spiritsword.png",
        [2] = "gfx_buttersword/notgold_spiritsword.png"
    }
    SwordProjectile = {
        Beam = "gfx_buttersword/rotating_butter.anm2",
        Splash = "gfx_buttersword/notgold_spiritsword.png"
    }
})
```