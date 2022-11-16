Welcome to Unofficial Monumenta Mod documentation.
Here you can see most of the changes added by Ascynx (and maybe other changes later down the line).

I'm not too sure what to add on this page, so idk.


# Mini articles

## DiscordRPC

### How to disable

Firstly do you really want to disable it ? <b>:((((</b>
<details>
<summary>If you really want to disable it</summary>

Pretty easy, you can see it in the <b>Discord Rich Presence</b> category of the mod's settings.

</details>

### How to edit the discord rpc
For most of it you can't without directly editing the code but there's 1 field of it that you can customize:<br>
<b>details</b> which you can find in your settings under the <b>Discord Rich Presence</b> category as <b>Discord rich presence details</b>.

#### What does details accept

Pretty much anything though it has a few dynamic keywords which will be replaced on its update.

<details>
<summary>Dynamic values</summary>

 * <b>{player}</b> => replaces itself by the name of the player using the mod.

 * <b>{shard}</b> => replaces itself by either the cool name (officialName of the shard) or if inexistant to the mod, the name of the shard as seen on tab.

 * <b>{holding}</b> => replaces itself by the name of the weapon in the main hand OR if empty will be <b>Air</b>.

 * <b>{class}</b> => replaces itself with the name of the class the player is currently playing as.

 * <b>{location}</b> => replaces itself with the location found by the location manager, will send back the name of the shard if doesn't exist.
</details>
