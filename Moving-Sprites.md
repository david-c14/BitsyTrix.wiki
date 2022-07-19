# Moving a Sprite using palettes
Bitsy 8.0

WORK IN PROGRESS - STILL EDITING

[[https://david-c14.github.io/BitsyTrix/moving_sprite_setup.gif|alt=movingsprite]]

Play a working demonstration [here](https://david-c14.github.io/BitsyTrix/cutscene.html)

This is about having a sprite follow you around the room. There are hacks available that can do this properly, but sometimes you just want a little bit of movement, this technique fakes it by using palettes. There is an alternative which is to use a series of rooms, and switch between them, so you have choices. This is just one way of doing things.

This is my basic setup:

[[https://david-c14.github.io/BitsyTrix/moving_sprite_setup.gif|alt=movingsprite]]

In this scenario, Alice is going to talk to Bob, and Bob will suggest that they go out through the exit down the corridor. When Alice moves down the corridor, I want Bob to follow.

In the image above, I've numbered the squares in the room where I want things to happen.

When Alice reaches 3, I want Bob to move to 1  
When Alice reaches 4, I want Bob to move to 2  
etc.

If Alice retraces her steps, Bob shouldn't move, he should just keep suggesting that they carry on down the corridor.

I'm going to put exits on all the numbered steps to control what's going on.   I can't really move Bob, so I'm going to use palette changes instead to make Bob disappear, and to make a series of Bob shaped tiles appear, one after another.

I'm also going to use the exits to allow Alice to appear to interact with the Bob sprite, even though she's really talking to a tile.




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