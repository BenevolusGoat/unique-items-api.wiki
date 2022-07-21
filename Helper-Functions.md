There are plenty of additional functions included in the API outside of modifiers. This page will list them all out.


## GetObjectParams

Fetch the parameters of a Unique Object at any point. Will return nil if the PlayerType provided is a non-registered modded character.

**UniqueItemsAPI.GetItemParams - 3 Arguments, 1 Return**
* ItemID `number`: Collectible ID of an item
* Player `PlayerType` | `EntityPlayer`: Either the PlayerType of a character or an EntityPlayer. The only difference this makes is whether or not EntityPlayer is passed into the Modifier functions via the Player parameter. PlayerType is automatically extracted from the player if EntityPlayer is given.
* noModifier `boolean`: Set to true to skip any modifiers that would affect the Unique Object.
* Return variable: Params `UniqueItemParams`
***

**UniqueFamiliarAPI.GetFamiliarParams - 3 Arguments, 1 Return**
* FamiliarVariant `number`: Variant of a vanilla familiar
* Familiar `EntityFamiliar` | `PlayerType` | `EntityPlayer`: Either the PlayerType of a character, an EntityPlayer, or EntityFamiliar. The only difference this makes is whether or not EntityPlayer is passed into the Modifier functions via the Player parameter. PlayerType is automatically extracted from the player if EntityPlayer or EntityFamiliar is given.
* noModifier `boolean`: Set to true to skip any modifiers that would affect the Unique Object.
* Return variable: Params `UniqueFamiliarParams`

***

**UniqueItemsAPI.GetKnifeParams - 3 Arguments, 1 Return**
* KnifeVariant `number`: Variant of a vanilla knife
* Familiar `EntityFamiliar` | `PlayerType` | `EntityPlayer`: Either the PlayerType of a character, an EntityPlayer, or EntityFamiliar. The only difference this makes is whether or not EntityPlayer is passed into the Modifier functions via the Player parameter. PlayerType is automatically extracted from the player if EntityPlayer or EntityFamiliar is given.
* noModifier `boolean`: Set to true to skip any modifiers that would affect the Unique Object.
* Return variable: Params `UniqueKnifeParams`

***

## GetCurrentMod

A simple function to fetch the mod being used by the current Unique Object

**UniqueItemsAPI.GetCurrentItemMod - 2 Arguments, 1 Return**
* ItemID `number`: Collectible ID of an item
* PlayerType `number`: PlayerType of a character
* Return variable: ModName `string`: Name of the currently used mod

***

**UniqueItemsAPI.GetCurrentFamiliarMod - 2 Arguments, 1 Return**
* FamiliarVariant `number`: Variant of a vanilla familiar
* PlayerType `number`: PlayerType of a character
* Return variable: ModName `string`: Name of the currently used mod

***

**UniqueItemsAPI.GetCurrentKnifeMod - 2 Arguments, 1 Return**
* KnifeVariant `number`: Variant of a vanilla knife
* PlayerType `number`: PlayerType of a character
* Return variable: ModName `string`: Name of the currently used mod

***

## ToggleCharacter

Disable/Enable a character from using their Unique Object. Does not affect the current setting in Mod Config Menu, and as such this feature only lasts the current play session.

**UniqueItemsAPI.ToggleCharacterItem - 3 Arguments**
* ItemID `number`: Collectible ID of an item
* PlayerType `number`: PlayerType of a character
* Toggle `boolean`: Set to false to disallow the character from using their Unique Object. Set to true to return to normal settings.

***

**UniqueItemsAPI.ToggleCharacterFamiliar - 3 Arguments**
* FamiliarVariant `number`: Variant of a vanilla familiar
* PlayerType `number`: PlayerType of a character
* Toggle `boolean`: Set to false to disallow the character from using their Unique Object. Set to true to return to normal settings.

***

**UniqueItemsAPI.ToggleCharacterKnife - 3 Arguments**
* KnifeVariant `number`: Variant of a vanilla knife
* PlayerType `number`: PlayerType of a character
* Toggle `boolean`: Set to false to disallow the character from using their Unique Object. Set to true to return to normal settings.