***updates to this information will be posted [here](https://rain-world-modding.github.io/rain-world-modding/pages/utility-mods/RegionCast.html)***

---

Everyone loves slugcats!<br>
Custom slugcat character mods are now *kind of* compatible with RegionCast's DiscordRP.

Note: *this section refers to mods that add a new slugcat to the game, not those that just modify sprite atlases or overwrite existing character slots.*

In the game's story mode, RegionCast reads and uses `Menu.SlugcatSelectMenu.SlugcatPage.colorName` to display on the DiscordRP. This is done from a hook to `Menu.SlugcatSelectMenu.SlugcatPage.Singal` if the... *singal* message is "START".

I'm specific about this because there are only a handful of "true" custom slugcat character mods out there and most overwrite an existing character's slot or do interesting things such as setting the colorName multiple times. Sporecat is the one I have based this system on and so far has been the only one to work as intended. Automaton will show "Black", and though I haven't tested them I assume patch mod slugcats will show the names of a vanilla slugcat or something.