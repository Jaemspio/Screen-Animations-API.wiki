Because of the fact this mod takes a very direct approach to freezing the game, it has some issues with in-game timers. (and perhaps modded timers) However, this mod provides 3 main functions to aid with mod compatibility:
1. `Game():IsPaused()`
* This mod overwrites "Game():IsPaused()" to also return true while this mod is playing an animation. (in addition to its original functionality)
2. `ScreenAPI.IsPlaying()`
* Return true if the mod is playing an animation and only if it is.
3. `Isaac.GetAchievementIdByName(name)`
* Returns the id of the achievement with the same name as the "name" field. If no achievements have that name, returns -1. This function is made to help with playing achievements, because there is so many of them.

***
If you have some code that you don't want to run if an animation is playing, simply add `if ScreenAPI.IsPlaying() then return end` or `if Game():IsPaused() then return end` to the top of your code block. Example:
```lua
--Prints "cheese" into the debug console every render frame as long as the game isn't paused.
mod:AddCallback(ModCallbacks.MC_POST_RENDER, function()
  if Game:IsPaused() then return end
  print("cheese")
end)
```
