# Locations

Currently locations are only used either in the discord rich presence or location notifier.

## Where to find/place the file

Those locations are stored as a resource in unofficial-monumenta/overrides/locations.json

to create a resource pack see [the shard override documentation](https://github.com/Ascynx/UnofficialMonumentaMod/wiki/Resource-Shard-Overriding#how-to-override-shards){:target="_blank"}

## File format
the main file format is:

```json
{
  "SHARD_IN_CAPITALS": [
    {
      "east": 0,
      "north": 0,
      "west": 0,
      "south": 0,
      "name": "Name of the location"
    }
  ],
}
```

<details>
<summary>Example</summary>

![image](https://user-images.githubusercontent.com/78341107/200115985-b4692a2e-f42c-48db-a4a4-b21fcdb2df3d.png)

</details>

### shard

The shard used to get the locations is the (short) shard in the tab list header put as full CAPITALS.
It is required for the shard in the file to be in capitals to be detected by the mod.

shard needs to be a FULLY CAPITAL String literal.

### Fields

#### Cardinal direction fields

<b>each cardinal direction points at the furthest point in the direction of the location.</b>

in Minecraft you'll see which direction you're facing from F3 as:

```Facing: Direction (toward Positive/Negative Z/X) (yaw / pitch)```

In this case, we'll only use the direction and can use which axis we are looking at.

Field accepts an integer

#### name field

The name field is used to refer to that location in the mod.
It's only requirement is to be a string literal.

Field accepts any String literal

### How to load my changes
It will reload automatically when:

 - You press F3 + T on your keyboard.

 - Close/Reopen the game.