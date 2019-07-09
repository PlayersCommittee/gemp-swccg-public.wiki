# Tips and Tricks for GEMP Development:

### Playtest Game Mode
* If you start a new game in "Playtest" mode, the game will have extra options enabled. Specifically, during your activate phase, you have the ability to take any number of cards from your deck into hand from your draw deck!  This makes setup way easier.
* The "test1", "test2", and "test3" accounts all have a special flag which allows you to play "Playtest" games. When y

### Testing Out Code
* When testing out your code, use the "Revert" functionality as much as you can to test out different combinations and different responses to cards. It'll save you having to re-set-up your game over and over again.

### Utilize the IntelliJ Debugger!
* The IntelliJ Debugger lets you stop at breakpoints and change code on the fly. Use it!

### Build high-activation default decks
* To get test games off the ground quickly, build a few decks which have large activation by default.  The "Starter" objectives work good for this.
* In your default decks, don't start any starting interrupts, otherwise it makes the game setup take longer.
* In your default decks, don't have any interrupts. Otherwise, you'll be prompted to play them EVERY phase, which makes setting up tests extremely tedious.
* In your default decks, play a lot of things like Rebel Troopers and Y-wings so you can quickly set up an environment without burning much force.

### Working with cards without images
* Oftentimes work on cards will start before the card images are available. Setting the testing text in the card's constructor will differentiate these cards, instead of showing as a blank image:
`setTestingText("Ree-Yees");`
* Don't forget to remove this code prior to committing.