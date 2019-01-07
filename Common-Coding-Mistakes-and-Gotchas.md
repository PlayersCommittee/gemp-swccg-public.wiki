# Below are a list of common coding mistakes and Gotcha's:

* All "Once per phase/turn/game" actions MUST include the GameTextActionId in the Action.  If you don't include the GameTextActionId, that action will NOT be enforced properly to the timeframe. The action will likely light up as a "possible" action, but the action will likely abort mid-action.

* When checking "GameConditions.isOncePerTurn(...)" make sure to include the playerId. If you do NOT include the playerId, then your card will light up when it should not (and will automatically cancel when the user tries to use it)

* If a card has multiple "Actions", make sure each action get it's own GameTextActionId.  

* It's OK to re-use the default GameTextActionId.OTHER_CARD_ACTION_X definitions. However, make sure that if you have 2 different actions on a card, that those actions use different action ids! Otherwise, GEMP will think it's something you already performed that phase/turn.

* Make sure to include both the "Set Icon" of Virtual Card AND the Set Icon of the underlying card (if it's visible).  The set icon of the original card is often overlooked because it's not on the half-slip printouts

* If a virtual card has the same NAME as an existing card, make sure to set "setVirtualSuffix(true)" on the card. Otherwise, the card will show up as non-V in the chat-log, and, more importantly: all deck lists (which could cause problems at a tournament if it is your official decklist).

* Cards with "getGameTextWhileActiveInPlayModifiers" only executed/built when the card hits the table. Therefore, you can't have any conditionals inside the code. You need to add everything in the "modifiers" list and if anything is conditional, then you need to use a "Conditional" inside your modifier.

* Gametext on Locations has a "light" and "dark" side. Make sure you are using the proper Filter.your() and Filter.opponent() respective of that side of the force.

* If you use "Reload Changes" inside IntelliJ and you change something in the code, make sure that the list of actions that the cards return is re-evaluated.  For example, if you change something in the "getGameTextWhileActiveInPlayModifiers" section, it will not automatically update if the card is already in-play.

* Make sure to restart the GEMP server every time you update your code. Otherwise, the changes won't show up.