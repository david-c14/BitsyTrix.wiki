# Adding a dialog in a cutscene style.
Bitsy 8.0

[[https://david-c14.github.io/BitsyTrix/cutscene.gif|alt=cutscene]]

Play a working demonstration [here](https://david-c14.github.io/BitsyTrix/cutscene.html)

This is about adding dialog to the game in a cutscene style, where the main action stops while the dialog takes place. The whole visual appearance of the game changes while the dialog takes place and then returns to the main action when the dialog is completed.

To do this, I'm using the exit functions that are available in a dialog.

The demo contains 3 rooms.
- The room with the game action
- A room with a background design representing character 1
- A room with a background design representing character 2

The dialog is structured like this: - 

- Exit to character room 1
- Text for character 1
- Page break
- Exit to character room 2
- Text for character 2
- Page break
- Exit to character room 1
- Text for character 1
- Page break
- ...
- Page break
- Exit to room for main game.

When you specify the exit function in a dialog, you can also specify the location in the destination room. 

In version 7, Bitsy's dialog system always tries to ensure that the dialog doesn't appear over the avatar.  So if you place your avatar at the bottom of the room, the dialog text will appear at the top. And if you place your avatar at the top, the dialog text will be at the bottom. That is no longer the case with version 8.

If you make your second and third palette colors the same, you can hide your avatar in the dialog rooms.

Here is the dialog code for my demo. I've added extra line breaks to make it easier to read. But you shouldn't do that. It can add extra blank lines or pages to the dialog.

```
{exit "2" 4 1}
Hello Little Rabbit.
What can I do for you today?
{pg}
{exit "3" 15 15}
I was wondering how you managed to do this cut-scene dialog.
{pg}
{exit "2" 4 1}
Well it's funny you should ask...{pg}It's all done with one long conversation
{pg}
{exit "3" 15 15}
Tell me more.
{pg}
{exit "2" 4 1}
The trick is to include multiple exit commands within the dialog.
Then you can move the conversation between two rooms.
If you place your avatar at the top of the room, you can force the dialog text to the bottom; and vice-versa.
{pg}
{exit "3" 15 15}
Oh. That's really clever. 
Thank you.
{pg}
{exit "0" 10 7}
```

One nice thing about this approach.  You don't need separate cutscene rooms for each possible interaction. Just one room for each character.

On the other hand, you could if you prefer create one cutscene room for each interaction, with illustrations of both characters. Then you can still use the exit function to control where the dialog appears, but stay in the same room.