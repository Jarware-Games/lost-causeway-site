# Mods

> How to make and install mods for Lost Causeway: ships, crew, items and more as folders of data, with an example to download.

Page: https://lostcauseway.com/mods/

Mods are folders of data the game reads when it starts: new ships, crew, items and more, and changes to the game's own. A
mod is JSON and pictures, and never runs code.

## Install a mod

1. In the game, open Options, then Mods, and choose **Open the folder**.
2. Put the mod's folder in it. A mod is a folder with a `mod.json` inside.
3. Start the game again. Options, then Mods lists what loaded and what was refused.

A mod with a mistake in it is refused whole, and `report.txt` in the mods folder says what is wrong, by file and field.
Delete a mod's folder to remove it. A saved run remembers the mods it was played with, and Continue asks first when one
is missing.

## Example: Banana Republic

[Download banana.zip](https://lostcauseway.com/mods/banana.zip)

A whole mod in a few small files: the **Banana Boat**, a frigate with a banana-shaped layout, its commander **Captain
Peel**, and **Banana toss**, a giant banana thrown out of an airlock. The first ship to run into it stops dead and spins
twice.

[Video: Banana Republic (0:20)](https://www.youtube.com/watch?v=QO3808xlRcI)

Unzip it into the mods folder, so that `banana` sits beside any other mods, and start the game. The Banana Boat is in the
hangar with the Banner's ships, and Captain Peel can command them too.

### What is in it

| File | What it holds |
| --- | --- |
| `mod.json` | The mod's id, name, version and format. |
| `ship.json` | The ship (hull, mounts, systems, starting crew) and its layout (rooms, doors, airlocks). |
| `crew.json` | Captain Peel, and the sheet of poses that draws him on deck. |
| `ability.json` | Banana toss: how it is aimed, how often, and what the banana does. |
| `hull_art.json` | The hull's picture, its mask and the outline shields and clicks follow. |
| `art/` | The pictures, all PNG. |

### Change it

Edit a number and start the game again. This is the whole of `ability.json`:

```json
{
  "$schema": "../definitions.schema.json",
  "$class": "AbilityDefinition",
  "id": "banana_toss",
  "display_name": "Banana toss",
  "description": "Throws a giant banana out of the airlock. The first ship to run into it stops dead and spins round twice.",
  "sprite": {"$texture": "art/banana_toss.png"},
  "targeting": "POINT",
  "reach": "EXTERNAL_DOOR",
  "range": 2500,
  "charge_time": 1,
  "cooldown": 20,
  "charges": 3,
  "effects": [
    {
      "$class": "DropSkidEffect",
      "thing_name": "a giant banana",
      "picture": {"$texture": "art/thrown_banana.png"},
      "radius": 110,
      "seconds": 30,
      "grow_seconds": 0,
      "flight_seconds": 1,
      "spin_deg": 720,
      "spin_seconds": 1.5,
      "trips": 1
    }
  ]
}
```

`charges` and `cooldown` say how often the banana can be thrown. Under `effects`, `radius` is how big it is in metres,
`seconds` how long it lies there, `spin_deg` how far a ship spins, `spin_seconds` how long that takes and `trips` how
many ships one banana catches.

## Make your own

Copy the banana folder, give each `id` a name of your own and change what you like. A file holds one definition or a
list of them, each with a `$class` and an `id`. A picture is a PNG inside the mod's folder, written as
`{"$texture": "art/x.png"}`. A definition marked `"$override": true` changes the game's own definition of that id and
keeps the rest of its fields. A mod cannot name a script, or a file outside its own folder.

Each time the game starts it writes `definitions.schema.json` and `mod.schema.json` into the mods folder. Point a file's
`$schema` at them, as the banana files do, and an editor such as VS Code checks the file as you type.
