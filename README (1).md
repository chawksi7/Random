# Pixel Arcade

A single-page browser arcade with four classic games. No build step, no dependencies, no network needed.

## Contact

For queries, message me on Instagram: [@lo.sientofnaf](https://www.instagram.com/lo.sientofnaf?fqnt=MTdhN3RteTV6YTlvMA==)

## Run it

Open `index.html` in any modern browser (desktop or mobile).

## Games

| Game | Goal | Controls |
|------|------|----------|
| **Pac-Man** | Eat every dot while avoiding three ghosts. Big dots let you eat ghosts for a few seconds. The side tunnel wraps around. 3 lives. | Arrow keys / WASD, or swipe |
| **Snake** | Eat food to grow. Walls and your own tail are fatal. It speeds up as your score rises. | Arrow keys / WASD, or swipe |
| **Breakout** | Bounce the ball to clear all bricks. 3 lives. | ← → / A D, or drag the mouse or finger |
| **Pong** | Play the AI. First to 5 points wins. | ← → / A D, or drag the mouse or finger |

## General controls

- **Space / Enter / tap**: start or restart
- **P**: pause or resume
- Best scores are saved per game in `localStorage`

## How it's built

- One HTML file with inline CSS and JavaScript, drawn on a single `<canvas>` (380 × 420)
- Each game is an object with `start()`, `step(dt)`, `draw()` and `info()`; a shared loop and menu switch between them
- Pac-Man uses a tile-based maze (`MZ` array) with smoothed movement between tiles; ghosts chase with some randomness
- Pointer events provide mouse, touch and swipe input

## Adding a game

1. Create an object with `name`, `help`, `start`, `step(dt)`, `draw`, `info`
2. Call `end('message')` when the game finishes
3. Add it to the `games` array
