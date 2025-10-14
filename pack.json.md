# this article is unfinished, but its public because idk how to hide articles lol
# Understanding pack.json<br>_by triggeredidiot_
<h6>(As of writing this article is for the up-incoming version of ResourcefulHands so some features may not exist in the thunderstore version)</h6>

### _This article assumes you understand how to read and write json files!_

### Here is a full pack.json example:
```json
{
    "name":"generated-game-assets",
    "desc":"Every game asset",
    "author":"Dark Machine Games",

    "pack-version":"0.50",
    "steamid":0,
    
    "guid":"generated.game.assets.unique",
    "hidden-from-list":true,
    "only-in-full-game":false,
    
    "game-string":"b0.50p",
    
    "textures-folder":"Textures",
    "sounds-folder":"Sounds",
    "icon-file":"pack.png",
    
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
The effect these have can be explained pretty easily with the following image

# Internal properties
The following properties are internal properties:
* guid
* hidden-from-list
* only-in-full-game
* game-string
* textures-folder
* sounds-folder
* icon-file
* format-version
    