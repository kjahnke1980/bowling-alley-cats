# Bowling Alley Cats

Dog bowlers, cat balls, milk-bottle pins. A 5-frame physics bowling game.

## Play

Open https://kjahnke1980.github.io/bowling-alley-cats/ — drag on the lane to aim, release to bowl, or hold the button to charge power. Pick a dog (Brutus, Biscuit, Dash), pick a cat ball, pick a venue. Five frames, one venue, 30-second turn timer. Perfect game: 150.

## The game

- The cat is the ball. The dog is the bowler. Ten glass milk bottles are the pins.
- Built in steps: scoring, input, physics, venue timers, alley reskin, launch clean, dog in frame. Each step has automated tests that run on load and in CI.

## Develop

The game is a single file, `index.html`. Open it in a browser to play; the automated tests run on load and report at the bottom of the page.
