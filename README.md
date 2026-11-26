# Simon Game

A browser-based version of the classic **Simon memory game**, built with **HTML, CSS and vanilla JavaScript**. Watch the sequence of flashing colors, then repeat it. Each level adds one more color.

<!-- Add a screenshot or GIF: ![Simon Game](screenshots/gameplay.gif) -->

**Live demo:** <your-github-pages-link>

## How to Play

1. Press **any key** to start the game.
2. A button flashes. Click it to repeat the sequence.
3. Each round adds one more color to the sequence.
4. Click the wrong button and the game is over. Press any key to play again.

## Features

- Randomly generated sequence that grows every level
- Level counter shown on screen
- Flash effects for the game's sequence and for the player's clicks
- Game-over message with a quick restart

## Tech Stack

- **HTML** for structure
- **CSS** for layout (Flexbox) and button styling
- **JavaScript** for game logic, DOM manipulation and event handling

## Project Structure

```
Simon-Game/
├── index.html   # Page structure and buttons
├── style.css    # Layout, colors and flash styles
└── app.js       # Game logic
```

## Run Locally

No installation needed.

```bash
git clone https://github.com/<your-username>/Simon-Game.git
cd Simon-Game
```

Open `index.html` in your browser.

## What I Learned

- Selecting and updating elements with the DOM
- Handling `keypress` and `click` events
- Managing game state (level, game sequence, user sequence)
- Using `setTimeout` for flash animations

## Future Improvements

- Sound effects for each button
- High score tracking
- Mobile-friendly layout and touch support

## Author

**Piyush Kumar**, B.Tech IT student at BPIT, Delhi
[GitHub](https://github.com/<your-username>) · [LinkedIn](<your-linkedin-url>)
