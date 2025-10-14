# this article is unfinished, but its public because idk how to hide articles lol
# Understanding pack.json<br>_by triggeredidiot_
<h6>(As of writing this article is for the up-incoming version of ResourcefulHands so some features may not exist in the thunderstore version)</h6>

### _This article assumes you understand how to read and write json files!_
_If you want to skip to what you need to do for making your own pack and don't care about advanced features [click here](https://www.google.com/search?q=placeholder)._
### Here is a full pack.json example:
```json
{
    "name":"generated-game-assets",
    "desc":"Every game asset",
    "author":"Dark Machine Games",

    "pack-version":"0.50",  -- added in an up-incoming update
    "steamid":0,
    
    "guid":"generated.game.assets.unique",
    "hidden-from-list":true,
    "only-in-full-game":false,
    
    "game-string":"b0.50p",  -- added in an up-incoming update
    
    "textures-folder":"Textures",
    "sounds-folder":"Sounds",
    "icon-file":"pack.png",
    "icon-filter":false,  -- added in an up-incoming update
    
    "format-version":3
}
```

For simplicity a pack.json can be split into 2 groups:
* Visual properties
* Internal properties

# Visual properties
The following properties are visual properties:
* name
* desc
* author
* pack-version
* steamid
* icon-file
* icon-filter

The effect these have can be explained pretty easily with the following images:
<img width="708" height="265" alt="image" src="https://github.com/user-attachments/assets/c5c554e4-ddb5-4073-8aae-2cc4adb2df0b" />
<br>
<img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/65446e12-6ef4-434b-955e-b83a9938fbf9" />

Note: the icon-file is the relative path of the icon (png/jpg)

i.e<br>
if the path to the icon is _"C:\\Users\\CoolPerson\Appdata\\Local\\r2modman_shit\pack_thingy\\icon.png"_<br>
the relative path would just be "icon.png"<br>
this is beacuse _"C:\\Users\CoolPerson\\Appdata\\Local\\r2modman_shit\\pack_thingy\\"_ is added behind the path automatically<br>

# Internal properties
The following properties are internal properties:
* guid
* hidden-from-list
* only-in-full-game
* game-string
* textures-folder
* sounds-folder
* format-version

These are slightly more complicated and function as follows:
### guid
This is a _**globally unique**_ identifier for your mod. This needs to be unique to your mod, for example, "[your username].[mod name]" would be unique enough. However, something like "hello.world" would obviously not be recommend due to how generic this is.

A guid is needed to help the game identify what packs are what this means _**it shouldn't change between pack versions**_.

### hidden-from-list
When true this just hides your mod from the list, this isn't really useful and is mainly used by the buggy dumptopack command.

### only-in-full-game
When true if you are playing the demo the pack won't be loaded at all. 