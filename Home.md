# Welcome to the RW-RegionCast wiki!

RegionCast is a BepInEx plugin for Rain World that adds Discord Rich Presence functionality!

---

## How does it work?

An owner of the "application" registered on Discord (that's me) must upload the thumbnail<br>
of the custom region to Discord's Rich Presence system. This means that if a region creator wants<br>
to have their thumbnail art featured, they must request it themselves.<br>

A JSON is maintained in the repository holding data relating to regions that have registered thumbnails.<br>
The side app (RCApp.exe) loads this JSON at launch and uses it to determine when a custom region has<br>
a thumbnail that can be indexed (if this is not the case, a default image is available).<br>
This same JSON is loaded and displayed neatly by [the RegionCast website](https://casheww.github.io/RW-RegionCast/).

The name of the region or subregion being displayed can be changed directly by region pack creators.<br>

- [Back to the main page](https://github.com/casheww/RW-RegionCast)
- [Latest release](https://github.com/casheww/RW-RegionCast/releases/latest)

---

## Changing RegionCast's behaviour with custom regions

### Thumbnails

This section is mostly for region pack creators or other interested parties.<br>
To submit a thumbnail for your region you can submit a GitHub issue using [this template](https://github.com/casheww/RW-RegionCast/issues/new?assignees=casheww&labels=custom+region+req&template=custom-region-request.md&title=Custom+Region+%3A+%5BRegion+name%5D).

### Replacement region names

To change a region/subregion name displayed on the DiscordRP, go to<br>
`./Mods/CustomResources/<region-pack-name>/World/Regions/<region-code>/`<br>
and add a file called `RegionCast.txt`.<br>

The side app will look in this file for lines using the following format:<br>
`region-name:name-to-display`<br>
e.g.: `Outskirts:not outskirts` would display "not outskirts" when the player is in Outskirts.<br>

This can be used to prevent spoilers, prevent leaks during region development while using the mod,<br>
and can be used to shorten names that reach the DiscordRP character limit. (This is a soft limit - <br>
nothing bad will happen if you reach it, but characters may be cut off with use of ellipses.)