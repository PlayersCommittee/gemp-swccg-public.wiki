# Files which need modifying:

* jCards.js  (adds a list of every card and the associated image)
* setXXX-rarity.txt  (list of every card in the set)
* cardFilter.js (for deckbuilder)
* CardCounts.java  (number of cards in the set)
* ExpansionSet.java
* Icon.java
* swccgFormats.json

See and example PR below (Note: it's missing the setXXX-rarity.txt and swccgFormats.json):
https://github.com/PlayersCommittee/gemp-swccg/pull/88 


# jCards.js + Images

There's a 2000 card list in the middle of the file that you'll add the images to.

Normal image example:
"202_1":"/gemp-swccg/images/cards/Virtual2-Light/leiaorgana.gif",

Objective/flip card example:
"210_25":"/gemp-swccg/images/cards/Virtual10-Light/thehyperdrivegeneratorsgone.gif",
"210_25_BACK":"/gemp-swccg/images/cards/Virtual10-Light/wellneedanewone.gif",

For sites, there's a function isBlueprintHorizonal (around line 3500). You'll need to add the card sets and card indexes to that lookup table.

Set 10:
if (setNo == 210) {
            return (cardNo == 15); // Hoth: Main Power Generators - before Ahch-To: Saddle was ready
			
Image specifications:
Follow the directions here:
http://www.starwarsccg.org/forums/viewtopic.php?f=188&t=67526#p1154882
http://www.starwarsccg.org/forums/viewtopic.php?f=188&t=67526#p1156289

For locations, the player's icons should be on the bottom (effectively facing that player).