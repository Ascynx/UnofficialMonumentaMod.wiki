# Texture Spoofing

Texture spoofing is tricking minecraft / optifine into rendering another item than what it actually is.

## How to spoof an item
To start with, locate your ```texture-spoof.json``` file in ```.minecraft/config/monumenta```

that file will contain every spoofed item.

### File format

```json
{
  "original item display name": {
    "item": "item as id",
    "displayName": "the item you want to spoof's name",
    "override": true|false
  }
}
```

#### What is what ?

<h5>original item display name</h5>
The original item display name is the display name of the item you want to change the visual of <b>in lowercase</b>

<h5>item</h5>

Item is the id of the item as ``namespace:item_name`` which most of the time will be something resembling ``minecraft:diamond_sword``

<h5>displayName</h5>

displayName is the name of the item you want to take the texture of <b>with capitals and spaces</b>

<h5>override</h5>

override is only really useful when rendering elytras or for the head slots, it will tell the mod that you still want the normal armor piece to render as well as the spoofed object.


accepts a boolean (on true will allow the render of armor under the spoofed item)

#### Example
for example:
I want to spoof my cutter of eons with the texture of the Sword of the Exiled.

I will add to my file:
```json
{
  "cutter of eons": {
    "item": "minecraft:diamond_sword",
    "displayName": "Sword of the Exiled",
    "override": false
  }
}
```
This will tell the mod:
I want to replace the texture of the cutter of eons with the material of the diamond sword with the display name of "Sword of the Exiled".<br>
Which Minecraft will interpret it as render a diamond sword.<br>
Optifine will interpret it as the item is a <b>diamond sword</b> with the name <b>Sword of the Exiled</b> so I will render the texture of the Sword of the Exiled.<br>

### How to load my changes

It will reload automatically when:

 - You press F3 + T on your keyboard.

 - Close/Reopen the game.
