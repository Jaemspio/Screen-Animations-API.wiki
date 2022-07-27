# Giantbooks
You can simply play giantbooks with 'ScreenAPI.PlayGiantbook', which has 2 possible uses:
1. `ScreenAPI.PlayGiantbook(id)`
* id - The id of the giantbook to play.
2. `ScreenAPI.PlayGiantbook(gfx, anim, player, config)`
* gfx - The root path to the .png file to be played.
* anim (optional) - The name of the animation to be played. ("appear" by default) Possible Values: "Appear", "Shake", "ShakeFire", and "Flip".
* player (optional) - The player to display the item/card above their head. This also requires the "config" field.
* config (optional) - An item config entry for the card/item to be displayed by the player. (Example: `Isaac.GetItemConfig():GetCollectible(1)`, displays, "The Sad Onion")

### Examples
These are simple examples and are meant to be executed as part of a callback, not just floating around in your "main.lua" file.
```
ScreenAPI.PlayGiantbook(GiantbookType.GIANTBOOK_NECRONOMICON) --Plays the Necronomicon giantbook
ScreenAPI.PlayGiantbook(GiantbookType.GIANTBOOK_SLEEP) --Plays the sleep animation that happens when you touch a bed
ScreenAPI.PlayGiantbook("gfx/workshop/giant.png") --Plays the "giant.png" file
ScreenAPI.PlayGiantbook("gfx/workshop/giant.png", "ShakeFire", Isaac.GetPlayer(), Isaac.GetItemConfig():GetCollectible(1)) --Plays the "giant.png" file while player index 0 holds up the Sad Onion for the duration of the giantbook
```

***
#Achievements