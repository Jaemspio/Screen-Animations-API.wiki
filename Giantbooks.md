## Vanilla Giantbooks
When it comes to playing Giantbooks animations from the base game, it's very simple. First, we of course need to add a check to make sure Screen API is installed:
    if ScreenAPI
        ScreenAPI.PlayGiantbook(id, player, config, animName)
    end