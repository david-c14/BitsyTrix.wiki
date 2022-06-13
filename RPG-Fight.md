# An RPG style fight
Bitsy 7.12

[[https://david-c14.github.io/BitsyTrix/fight.gif|alt=fighting]]

Play a working demonstration [here](https://david-c14.github.io/BitsyTrix/fight.html)

This is about an rpg style fight.

To do this, I'm using 2 rooms. On containing the monster to fight, and a second room containing the treasure that the monster is guarding.

If the player wins the fight, we exit to the second room making the monster's sprite disappear and allowing the player to collect the treasure.

If the player loses the fight, they die and the game ends.

To manage the health points of the player, and the monster, we use variables.
- hp is a variable for the health of the player and it starts at 50
- ghost is a variable for the health of the monster and it also starts at 50

The fighting action is managed in a dialog. Each time you approach the monster, the dialog is triggered and a round of fighting takes place.

1. we have a shuffle dialog to select a random amount of damage that you can do to the monster. Each option in the shuffle has a piece of text to say how much damage you inflicted and a piece of code to lower the `monster` variable by that amount.

1. Then we use a branching dialog. If the `monster` variable has reached zero or less, then we say that the monster is dead, and we exit to the second room.

1. If the monster is not dead, then the alternative branch of the dialog allows the monster to fight back. It has another shuffle dialog. Each option has a piece of test to say how much damage the monster inflicted on you, and a piece of code to lower your `hp` variable.

1. Finally we have another branching dialog. If the `hp` variable has reached zero or less, then you are dead and we end the game.

1. Otherwise we write out your health and that of the monster, by using the `say` function to print the values of the `hp` and `ghost` variables

Here is the full fight dialog code

```
You strike at the {wvy}ghost{wvy}{pg}{shuffle
  - You miss
  - You do 2 points of damage{ghost = ghost - "2"}
  - You do 10 points of damage{ghost = ghost - 10}
  - You do 12 points of damage{ghost = ghost - 12}
}{
  - {ghost} < 1 ?
    {pg}You have killed the {wvy}ghost{wvy}{exit "1" 8 7 "fade_w"}
  - else ?
    {pg}The {wvy}ghost{wvy} attacks you{pg}{shuffle
      - And misses
      - And does 4 points of damage{hp = hp - 4}
      - And does 7 points of damage{hp = hp - 7}
      - And does 9 points of damage{hp = hp - 9}
    }{
      - {hp} < 1 ?
        {pg}You are dead.{pg}{end}Better luck next time.
      - else ?
        {pg}You have {say hp} health points
        The {wvy}ghost{wvy} has {say ghost} health points.
    }
}
```