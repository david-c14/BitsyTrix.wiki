# Exit Locks.

Whenever you change to a new room. All the exits and endings are unlocked.

Normally this should be fine.

But sometimes you want to trigger dialog from an exit or an ending, and have an explicit exit from within the dialog. In that case you must lock the exit that triggered the dialog *after* your explicit exit.

This dialog, triggered by an exit is wrong:

```
{property locked true}{exit "0" 2 13}
```

When I trigger this, it will lock the exit, meaning that it shouldn't operate. Then it will transport me to room 0, location 2,13.

*However* after it's transported me it will unlock all the exits and endings, even if I was in room 0 to start with. This means that when the dialog finishes, it will carry out the action that triggered it, and I will be transported to the original exit destination. I won't end up at 2,13 where I intended.

Instead if you need to prevent the default behaviour of the exit that triggered the dialog, you should do that at the end of the dialog, *after* any explicit end or exit; like this:

```
{exit "0" 2 13}{property locked true}
```
