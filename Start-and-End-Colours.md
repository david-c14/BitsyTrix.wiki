# Controlling the background colour at the start and end of a game
Bitsy 8.0

[[https://david-c14.github.io/BitsyTrix/colours1.gif|alt=Start and End Colours]]

Play a working demonstration [here](https://david-c14.github.io/BitsyTrix/colours1.html)

This is about controlling the background colours at the start of the game, and at the end.

To do this, I'm using the exit functions that are available in a dialog.

Start and End dialogs take place outside of rooms. No room is visible, the dialog text is shown against a plain background. But that background colour is the background colour of the current palette. Which is the palette of the current room.

The first room that the game starts in, is the room containing your avatar during design. 

In our example we have a single room in the game, with a single exit. It uses the default blueprint palette, and the background colour is a cobalt blue.

To make the game start with an orange background, we create a new room, assign it a new palette with the orange background that we want, and we place our avatar in that room. But we don't want the player to actually start playing in that orange room; so we need to move the player to the blue room *during* the start dialog. We use the exit from dialog function to do that.

```
Orange background{pg}{exit "0" 3 3}
```

The text of the dialog says 'Orange background' and then we exit to room 0, which is the room where we want the player to actually start. We put the page break into the dialog to ensure that the background doesn't change colour until the player presses a key.

When we get to the ending, we can do a similar thing, using the exit from dialog function to move the player between rooms during the dialog to control the palette, and thereby to control the background colour. For the ending in the demo we use 6 rooms with different palettes.

```
{exit "2" 0 0}Do not go gentle
{pg}{exit "3" 0 0}into that good night.
{pg}{exit "4" 0 0}Rage,
{pg}{exit "5" 0 0}rage
{pg}{exit "6" 0 0}against the dying of the light.
{pg}{exit "7" 0 0}{clr1}fin{clr1}
{pg}
```

Here I've used page breaks so that the colour changes occur when the player moves to the next page of dialog.  But you can make these colour changes in the middle of the line if you wish. Even in the middle of words.

```
{exit "2" 0 0}Time {exit "3" 0 0}en{exit "4" 0 0}ough {exit "5" 0 0}to {exit "6" 0 0}die{exit "7" 0 0}
```

In bitsy 8.0 you can now change the palette of the current room from within a dialog. So we can achieve the same fade out using just a range of palettes, without having separate rooms. Our fade out dialog now looks like this:

```
{exit "2" 0 0}Do not go gentle
{pg}{pal "4"}into that good night.
{pg}{pal "5"}Rage,
{pg}{pal "6"}rage
{pg}{pal "7"}against the dying of the light.
{pg}{pal "8"}{clr1}fin{clr1}
{pg}
```