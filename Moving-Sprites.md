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

I'm going to need 7 palettes.  One for the initial state of the room, and then 1 more for each of the 6 steps that Bob takes (onto squares 1-6)

Each of those palettes is going to need extra colours in.

Here is my first palette:

```
PAL 0
0,0,0
128,159,255
255,255,255
0,0,255
255,255,255
0,0,0
0,0,0
0,0,0
0,0,0
0,0,0
0,0,0
NAME blueprint
```

Bob initially has colour 4, which is white,  I also want 6 tiles that look like Bob and I'll place them in squares 1-6.   The first has colour 5 (which is currently black), the second tile has colour 6 (also black) etc.

This is my second palette

```
PAL 1
0,0,0
128,159,255
255,255,255
0,0,255
0,0,0
255,255,255
0,0,0
0,0,0
0,0,0
0,0,0
0,0,0
NAME 1
```

Colour 4 has gone from white to black, which is what makes the real Bob sprite disappear. And Colour 5 has gone from black to white, which makes that first Bob tile appear.

In the subsequent palettes, I keep switching the white colour down one line at a time.

Now I'm going to place exits on all the numbered tiles. 

Let's start with the exit on tile 3, its dialog looks like this:

`{state = 1}{pal "1"}{property locked true}`

We're going to keep track of a state variable to let us know where we've got to, we change the palette to palette 1, and this cause Bob to appear to move to the tile 1 position. The exit needs to be locked, because if we allow the exit to complete, it will reset the palette.  

the exit on tile 4 has a dialog like this:

`{state = 2}{pal "2"}{property locked true}`

and so on.  As we proceed down the corridor, we switch palettes one at a time making it look as though Bob is following us.

But there's a couple of problems here.   The first is that if we go back up the corridor, we'll encounter these exits again, in reverse order, causing Bob to run away from us.  That's not what we want,   so we'll use the state variable; we only want to change palette if we are in the correct state. Let's change the first dialog to have a conditional branch.

```
{
  - state < 1 ?
    {state = 1}{pal "1"}
}{property locked true}
```

Now we only change the palette once for each exit.

The second problem we have is that we want to make the Bob tile behave like a sprite, we want a conversation, and we don't want to be able to go past it. We can do that using the same exits. The exits on numbered tiles 1 and 2 don't need the palette switching, and the exits on 7 and 8 won't need our Bob dialog, but basically the exits do two things.  Either they move the palette forward, *or* they prevent us from moving past Bob by shifting us back to the square in front of him.

```
{
  - state == 1 ?
    {exit "0" 9 2}{pal "1"}It's just to the right
}{property locked true}
```
