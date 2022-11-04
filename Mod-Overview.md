# Giantbooks
You can simply play giantbooks with 'ScreenAPI.PlayGiantbook', which has 2 possible uses:
1. `ScreenAPI.PlayGiantbook(id)`
* id - The id of the giantbook to play. Enums can be found [here](https://github.com/Jaemspio/Screen-Animations-API/wiki/Enums#giantbooks).
2. `ScreenAPI.PlayGiantbook(gfx, anim, player, config, layerData)`
* gfx - The root path to the .png file to be played.
* anim (optional) - The name of the animation to be played ("appear" by default). Possible Values: "Appear", "Shake", "ShakeFire", and "Flip".
* player (optional) - The player to display the item/card above their head. This also requires the "config" field.
* config (optional) - An item config entry for the card/item to be displayed by the player (Example: `Isaac.GetItemConfig():GetCollectible(1)`, displays, "The Sad Onion").
* layerData (optional) - A table containing the color of each animation layer (Example: `{poof = Color(0.5, 1, 0.5, 1, 0, 0, 0), bg = Color(1, 0.5, 0.5, 1, 0, 0, 0)}`, causes the animation's poof to be green and the background to be red).

### Examples
These are simple examples and are meant to be executed as part of a callback, not just floating around in your "main.lua" file.
```lua
ScreenAPI.PlayGiantbook(GiantbookType.GIANTBOOK_NECRONOMICON) --Plays the Necronomicon giantbook
ScreenAPI.PlayGiantbook(GiantbookType.GIANTBOOK_SLEEP) --Plays the sleep animation that happens when you touch a bed
ScreenAPI.PlayGiantbook("gfx/workshop/giant.png") --Plays the "giant.png" file
ScreenAPI.PlayGiantbook("gfx/workshop/giant.png", "ShakeFire", Isaac.GetPlayer(), Isaac.GetItemConfig():GetCollectible(1)) --Plays the "giant.png" file while player index 0 holds up the Sad Onion for the duration of the giantbook
```

***
# Achievements
Similar to giantbooks, you can play achievements with 'ScreenAPI.PlayAchievement', which has 2 possible uses:
1. `ScreenAPI.PlayAchievement(id, duration, canSkip)`
* id - The id of the achievement to play. Enums can be found [here](https://github.com/Jaemspio/Screen-Animations-API/wiki/Enums#achievements).
* duration (optional) - How many frames to play the achievement for. (90 by default)
* canSkip (optional) - If the player can press the action key to end the achievement early. (true by default)
2. `ScreenAPI.PlayAchievement(gfx, duration, canSkip)`
* gfx - The root path to the .png file to be played.
* duration (optional) - How many frames to play the achievement for. (90 by default)
* canSkip (optional) - If the player can press the action key to end the achievement early. (true by default)

### Examples
These are simple examples and are meant to be executed as part of a callback, not just floating around in your "main.lua" file.
```lua
ScreenAPI.PlayAchievement(AchievementType.ACHIEVEMENT_DEAD_GOD) --Plays the "Dead God" achievement
ScreenAPI.PlayAchievement(Isaac.GetAchievementIdByName("Dead God")) --Alternate way of playing the "Dead God" achievement
ScreenAPI.PlayAchievement("gfx/workshop/achieve.png", 120) --Plays the "achieve.png" file for 120 frames
```

***
# Nightmares
Have you ever wanted to play the end of stage nightmare animation in the middle of a level? No? Me neither! Well now you can!
1. `ScreenAPI.PlayNightmare(id, canSkip)`
* id - The id of the nightmare to play. There are no enums for the nightmare animations because they don't have built-in names and I'm lazy.
* canSkip (optional) - If set to true, the player can end the animation by press the space key. (true by default)
2. `ScreenAPI.PlayNightmare(anm2, canSkip)`
* anm2 - The root path to the .anm2 file to be played during the nightmare.
* canSkip (optional) - If set to true, the player can end the animation by press the space key. (true by default)

### Examples
These are simple examples and are meant to be executed as part of a callback, not just floating around in your "main.lua" file.
```lua
ScreenAPI.PlayNightmare(1) --Plays the, "Isaac Suffocating in a Chest" nightmare
ScreenAPI.PlayNightmare(5, false) --Plays the, "Isaac gets hit by a ball" nightmare, but the player can't skip it
ScreenAPI.PlayNightmare("gfx/workshop/nightmare.anm2", true) --Plays the "nightmare.anm2" file
```

***
# Custom Animations
I bet you're thinking, "So what if I want to play an animation that isn't a Giantbook, Achievement, or Nightmare, but I still want to freeze the game while it's playing!" Well, you can do that too!
* `ScreenAPI.PlayCustomAnimation(anm2, anim, duration)`
* anm2 - The .anm2 file to play. Will be rendered to the center of the screen.
* anim (optional) - The name of the animation to play. (the first animation by default)
* duration (optional) - Specify the number of frames it will last for, allowing you to either end the animation sooner, or keep the game paused for a bit after it ends. If not specified, it will simply end when the animation ends.

### Example
This is a simple example and it should be executed as part of a callback, not just floating around in your "main.lua" file.
```lua
ScreenAPI.PlayCustomAnimation("gfx/ui/myCoolAnimation.anm2") --Play "myCoolAnimation.anm2" while pausing the game until it finishes
```

***
# Cutscenes
Cutscenes behave similar to Custom Animations, but will automatically end the game when they're done. They also have the paper from the intro by default in the background. You can simply cover up the whole screen if you don't want the background.
* `ScreenAPI.PlayCutscene(anm2, sound, canSkip)`
* anm2 - The .anm2 file to play. Will be rendered to the center of the screen.
* sound (optional) - The sound to be played during the animations. No other sounds can be played during the cutscene.
* canSkip (optional) - If the player can skip the cutscene by pressing the space key. (true by default)
