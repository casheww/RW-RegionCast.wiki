***This information is no longer being updated. Go [here](https://rain-world-modding.github.io/pages/utility-mods/RegionCast.html)!***

<br/><br/><br/><br/><br/><br/><br/><br/><br/>

---

This page is mostly for region pack creators or other interested parties.

### Thumbnails

To submit a thumbnail for your region you can submit a GitHub issue using [this template](https://github.com/casheww/RW-RegionCast/issues/new?assignees=casheww&labels=custom+region+req&template=custom-region-request.md&title=Custom+Region+%3A+%5BRegion+name%5D) or by contacting me via Discord.

### Replacement region names

*Note: this requires the region pack to be installed using [Garrakx's CRS](https://github.com/Garrakx/Custom-Regions#readme) to find the region path.*

To change a region/subregion name displayed on the DiscordRP, go to `./Mods/CustomResources/<region-pack-name>/World/Regions/<region-code>/` and add a file called `RegionCast.txt`.

The side app will look in this file for lines using the following format:<br>
`region-name:name-to-display`<br>
e.g.: `Outskirts:not outskirts` would display "not outskirts" when the player is in Outskirts.

This can be used to prevent spoilers, prevent leaks during region development while using the mod,
and can be used to shorten names that reach the DiscordRP character limit. (This is a soft limit - 
nothing bad will happen if you reach it, but characters may be cut off with use of ellipses.)