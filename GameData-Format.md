Bitsy saves it's gamedata in a text format. Usually this is stored in a `<script>` tag inside your game's html

The file content is divided into objects, separated by blank lines. 

#### Opening Dialog

The first line of the file is the opening dialog, it follows the rules for [dialog data](GameData-dlg). If your opening dialog is complex, then the first line may be a triple quote `"""` and the dialog will be on multiple lines terminating with another triple quote. This is standard for complex [dialog data](GameData-dlg).

#### Comments

Lines that begin with a hash (`#`) are comments and normally ignored, but bitsy will expect to find a specific version comment after the opening dialog.

```
Write your game's title here.

# BITSY VERSION 8.0

```
#### Flags

Lines that begin with an exclamation are flags and are used to specify the format of the file. This can allow a newer bitsy engine to understand older gamedata formats

```
! VER_MAJ 8
! VER_MIN 0
! ROOM_FORMAT 1
! DLG_COMPAT 0
! TXT_MODE 0
```

#### Font settings

`DEFAULT_FONT` is an optional setting to indicate the name of the default font for dialogs. It will not normally be needed in the file if the game uses the standard ascii font

`TEXT_DIRECTION` is an optional setting to indicate that dialog should be rendered from right to left

```
DEFAULT_FONT arabic

TEXT_DIRECTION RTL
```

#### Rooms

Each [room](GameData-room) in the game begins with a line that starts with `ROOM`. The room data includes which tiles are used for the room, the name of the room. Any items in the room. All the exits and endings in the room. The palette to use for the room. And since Bitsy 8, any alternative avatar to use in the room and any tune associated with the room

#### Tiles

Each [tile](GameData-til) begins with a line that starts with `TIL`. The tile data includes the bitmap for the tile, possibly more than one if the tile is animated, the tile's name, the foreground and background colors, and whether or not this tile represents a wall.

#### Sprites and the default Avatar

Each [sprite](GameData-spr) begins with a line that starts with `SPR`. The sprite data includes the bitmap for the sprite, possibly more than one if the tile is animated; the sprite's name; the foreground and background colors; which [room](GameData-room) the sprite is in, and where in that room; any [dialog](GameData-dlg) and whether or not to play a [blip](GameData-blip). 

The game will always contain a sprite with the id `A`. This is the default avatar. The avatar's initial [inventory](GameData-item) is also stored in the sprite data.

#### Items

Each [item](GameData-itm) begins with a line that starts with `ITM`. The item data includes the bitmap for the item, possibly more than one if the item is animated; the item's name; the foreground and background colors; any [dialog](GameData-dlg) and whether or not to play a [blip](GameData-blip).

#### Dialogs

Each [dialog](GameData-dlg) begins with a line that starts with `DLG`. The dialog data contains the text and code of the dialog and a name.

#### Variables

Each [variable](GameData-var) begins with a line that starts with `VAR`. The variable data includes the initial value for the variable.

#### Tunes

Each [tune](GameData-tune) begins with a line that starts with `TUNE`. The tune data contains the name of the tune, along with it's notes, instruments and tempo.

#### Blips

Each [blip](GameData-blip) begins with a line that starts with `BLIP`. The blip data contains the name of the blip, along with it's note, volume profile instrument and speed.

#### Fonts

Each [font](GameData-font) begins with a line that starts with `FONT`. The font data contains all of the characters of the font, and it's default size. Fonts may be stored in the gamedata itself, but they are more commonly stored in a separate `<script>` tag. 



