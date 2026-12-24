# JavaScript Hangman

A word guessing game in plain JavaScript. You get a hint and five wrong guesses before the drawing is complete.

- **Play:** [javasripthangman.netlify.app](https://javasripthangman.netlify.app/)
- **Built in:** 2021, as a first JavaScript project

## How it works

- `script.js` picks a random word from the `words` list and shows its meaning as the hint.
- You guess by pressing a key or clicking a letter. Repeated letters are ignored.
- Each wrong guess draws the next part of the figure on a canvas.

## Run it

Download the project and open `index.html` in a browser. There is nothing to install. Bootstrap and Font Awesome load from the internet.

## Limits

- There are only ten words. To add more, edit the `words` list in `script.js`.
