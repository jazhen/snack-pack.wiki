## Project Summary & Functionality

Inspired by [WarioWare Gold – Launch Trailer (Nintendo 3DS)](https://youtu.be/4YH7TGWLg7w?t=24) This is a game consisting of 3-5 microgames (to start, more if time permits). Users will have limited time to complete a given microgame. These microgames will be extremely short and simple (<5 seconds, 1 main "action" per game), with the intention to quickly increase the game pace as rounds are completed. Each round will consist of 3-5 randomly chosen microgames from the list at a given difficulty level. The difficulty level of the microgames will increase as rounds completed increases.

***

### List of microgames

**Typing**

* Base: 3 letter word
* Level scaling: number of letters/words increases
* UI: show each letter as key caps, gray out letters on click, highlight red then reset on misspell

**Reaction**
* Base: press ‘space’ key when image appears (like whack-a-mole)
* Level scaling: window for valid press gets shorter
* UI: empty, until image appears

**Button Mashing**
* Base: press ‘space’/random key 5 times
* Leveling scaling: press ‘space’/random key X times
* UI: key to press in middle of screen, bar on top of screen that fills up until 100% key presses achieved

***

### MVP List
1. Splash page / instructions
2. Each game is playable individually
3. Implement rounds where games are randomly chosen for each round
4. Implement difficulty increase on rounds completed
5. (bonus) Local storage to persist user's high scores (rounds completed), Google Firebase to persist all-time high scores

***

### Implementation Timeline

**Day 1**: Setup all necessary Node modules (webpack up and running). Write a basic entry file and layout a template for game logic.
  * render splash page with instructions

**Day 2**: Find a dictionary of words for typing microgame. Use onkeypress handlers to implement game logic.
  * get typing microgame completed

**Day 3**: Building on yesterday's experience to create two (simpler microgames). Should use similar logic as typing microgame.
  * get reaction microgame completed
  * get button mashing microgame completed

**Day 4**: Get game loop working and essentially have a fully functionally game.
  * get game rounds working with randomly chosen games for each round

**Day 5**: Complete game by adding difficulty scaling so microgames get more difficult as rounds progress.
  * implement difficulty scaling 