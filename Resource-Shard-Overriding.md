## Shard Resource Overriding

### Why ?

The feature of overriding the shards was created to leave the ability for the users to add a shard to the loaded ones or edit an already existing one.

<details>
If you're asking whether or not it's because I'm too lazy to modify already existing ones, you'd be totally right.
</details>

### How to override shards
<span id="resourcepack"></span>
To start with, you're going to need to create a resource pack.

#### Where to place/create the resource pack
To do so, you'll need to move to your ```resourcepacks``` folder either in ```.minecraft``` or your instance.


#### pack.mcmeta file
For a resource pack, you'll need to place a [pack.mcmeta file](https://minecraft.fandom.com/wiki/Resource_pack#Contents) and have the assets folder where the overriding resources will be located.

the ```pack.mcmeta``` file needs to be in the format:

```
{
	"pack": {
		"pack_format": 8,
		"description": text or json text 
	}
}
```
pack_format's number is very important as it tells the game for which version the resource pack is meant for. You can see which number means what version [here](https://minecraft.fandom.com/wiki/Resource_pack#Pack_format)

#### pack structure

See [resource pack structure](https://minecraft.fandom.com/wiki/Resource_pack#Folder_structure)

```assets/(namespace)/directory/file``` or in this case: ```assets/unofficial-monumenta-mod/override/shards.json```

![path](https://user-images.githubusercontent.com/78341107/200113997-6a4b445b-3032-4f77-98ae-e2cca3811505.png)

the format of ```shards.json``` is as follows:

```json
{
    "shard_name": {
        "name": "the shard's name (see in tab list)",
        "officialName": "official name (non tab list name)",
        "shardType": "the type of the shard as a uppercase string",
        "maxChests": "either a number or nothing"
    }
}

```
<details>
<summary><b>Examples</b></summary>
Example for a single shard.

![shardSingle](https://user-images.githubusercontent.com/78341107/201746034-d053c3a4-66e0-436a-8f00-ac2d788a495f.png)


Example for multiple shards.

![shardMultiple](https://user-images.githubusercontent.com/78341107/201746179-370e93cd-bbc6-413b-b90f-645e264d1ba1.png)

</details>
<h4>Fields</h4>

<h5>name</h5>
the <b>name</b> is the same as the key used to access the shard,
this key is used by the shard parser to see which shard the player is in (takes from the tab list header).

the field accepts String literals

<h5>officialName</h5>
<b>officialName</b> is the name considered official.
It is currently used by the Discord Rich Presence to say which shard the player is on but more elegantly.

the field accepts String literals
<h4>shardType</h4>
<b>shardType</b> can only be one of 4 strings

<b>OVERWORLD</b>, <b>DUNGEON</b>, <b>STRIKE</b> or <b>MINIGAME</b>

(if you want to trigger the chestCountOverlay, you'll require to set the type as "STRIKE")

the field accepts String literals of <b>OVERWORLD</b>, <b>DUNGEON</b>, <b>STRIKE</b> or <b>MINIGAME</b>

<h4>maxChests</h4>
<b>maxChests</b> is a <b>non required field</b> if the type isn't strike, if it is however,
you'll need to set it to either 0 (mod will take is as unknown and won't render it) or a number above (will render it.)

the field accepts integers.

#### How to apply my changes
##### There are multiple ways to reload resource packs, the main ones being:

 - Pressing the keys: ```F3``` and ```T``` on your keyboard at the same time.

 - Closing the resource pack screen having added/removed/moved an active resource pack.

 - Closing and reopening Minecraft.