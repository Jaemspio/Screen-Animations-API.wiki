# Giantbooks
You can simply play giantbooks with 'ScreenAPI.PlayGiantbook', which has 2 possible uses:
1. `ScreenAPI.PlayGiantbook(id)`
* id - The id of the giantbook to play.
2. `ScreenAPI.PlayGiantbook(gfx, anim, player, config)`
* gfx - The root path to the .png file to be played.
* anim (optional) - The name of the animation to be played ("appear" by default)
* player (optional) - The player to display the item/card above their head. This also requires the "config" field.
* config (optional) - An item config entry for the card/item to be displayed by the player. (Example: `Isaac.GetItemConfig():GetCollectible(1)`, displays, "The Sad Onion")

***
