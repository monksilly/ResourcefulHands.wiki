# Custom hand sprites tutorial <br>_by balabanobo_
<h6>(This tutorial references content contained in the White Knuckle server)<br>(Additionally, some information has been tweaked for formatting making it slightly different from the google docs version)<br></h6>

You’re going to want to start by gathering the reference sprite sheets in the modding-resources
thread “Hand Sprites”.

<img width="1200" height="250" alt="image" src="https://github.com/user-attachments/assets/4c588d1d-7156-4b6f-b51e-bb8a738a3d87" /><br>

Here is the basic template for the hands that exist in the game (not all are currently in
use, and there are two others that are not included in this picture, one being a light spoiler). 

I have also made some extra tools that should help people produce their own hands more easily. This Troubleshoot Textures pack contains all the sprites currently used for hands and items in the game gathered into one place and named properly. You can run this mod and check to see which sprites are used where, and compare them in the sheet via the letter and number markings for most sprites.

https://thunderstore.io/c/white-knuckle/p/Balabanobo/Troubleshoot_Textures/

When drawing your own hand sprites make sure that you are keeping your art within the dimensions of each section, as having it spill over will cause unwanted pixels to show up around the edges of other sprites in game. Make sure while you are working on your hands to periodically test your sprites using either a test mod pack, or replacing the sprite sheets in another working mods plugins folder.

On that note, let’s talk about compatibility with RH. First we need to get everything running on our machine. I would recommend using r2modman for downloading BepinEx and RH mod to make things as simple as possible. The rest of my guide will be based on that process. [Link to r2modman](https://thunderstore.io/package/ebkr/r2modman/)

Make your profile for White Knuckle and find the Mods in the Online tab. You can grab BepinEx and RH here directly, or just download a mod that uses them as dependencies like my DDMA Hands mod (it will prompt you to download everything that it needs automatically).

Here is the basic structure of an updated Mod Pack using RHmod.
Going into the structure: plugins > [Modpack Folder] > [Specific Mod Folder]

<img width="1246" height="300" alt="image" src="https://github.com/user-attachments/assets/997854a2-4d90-459c-a721-0b7f6eee98f7" />

_Modpacks can contain multiple Mod folders inside them, so packaging things like palette swaps or just multiple mods together is possible. This is used when [making it a thunderstore mod](https://github.com/triggered0idiot/ResourcefulHands/wiki/Replacing-hand-sprites#making-it-a-thunderstore-mod)._
<br>
### Here we have what RH looks for in each mod:
* Folder containing your replacement assets. “Textures” for replacing sprites, and “Sounds” for audio.
* An info.json specific to your mod
* A pack.png used as an icon for your pack in menus.

**All 3 of these are required for your Pack to work properly so double check everything is correct when troubleshooting your mod.**

### Here is what info.json would contain:
```json
{
  "name": "DDMA Hands",
  "desc": "Play as a Decommissioned Deep Maintenance Android. Continued service was deemed too expensive in comparison to class-D personal.",
  "author": "Balabanobo",
  "steamid": 0,
  "guid": "Bala.DDMA_Hands",
  "hidden-from-list": false,
  "only-in-full-game": false,
  "format-version": 1
}
```
### _**It is VERY important that your “guid” is unique to your pack.**_
The rest is used for display in the in game settings when picking your pack. <br> The code provided is usually enough for a pack however for more information about info.json see [this article](https://www.google.com/search?q=placeholder).
<br>Last thing to note, the names of your replacement files (i.e the files in the Textures and Sounds folders) need to be _**exactly the same**_ as the _**files in game**_, best practice is to simply reference an already working pack and copy their names.

With all this done, you are ready to play with your new hands! You can drop your pack folder into “Plugins” and select it in game. 
Now, if you wanted to make your own Thunderstore mod, there are a few extra steps.

# Making it a thunderstore mod
First, make sure you have your own team on thunderstore.
Afterwards, when setting up the thunderstore mod's structure follow the format guide on their page [here](https://thunderstore.io/c/white-knuckle/create/docs/).
### Using the Troubleshoot_Textures pack as reference:
<img width="1200" height="450" alt="image" src="https://github.com/user-attachments/assets/9013c132-8b48-4d7f-b0b5-db56c48d8a91" /><br>

Your .zip will look like this, and your file path to the sprites will be through:
plugins > Troubleshoot Pack > Textures 
Make sure your icon.png is the exact correct dimensions, as the Thunderstore wont accept your mod if it is incorrect.
Opening the manifest.json here, you can see the name and version number, The description is what shows next to your thumbnail in the store, and the dependencies should just be Resourceful hands as shown here.
```json
{
  "name": "Troubleshoot_Textures",
  "version_number": "0.1.4",
  "website_url": "",
  "description": "Replacement Sprite Sheets for use with Resourceful Hands",
  "dependencies": [
    "triggered_studio-ResourcefulHands-0.9.51"
  ]
}
```
###### Small note, the 0.9.51 at the end of triggered_studio-ResourcefulHands should ideally be the same version as the ResourcefulHands version you used to make the pack

You can test you mod pack works properly before uploading to the store via import local mod here: 

<img width="771" height="768" alt="image" src="https://github.com/user-attachments/assets/7535e249-4c9f-4868-a631-a215bfc1d292" />

And once you have made sure everything is working as intended, you can upload your mod to the Thunderstore for easy sharing with the community!