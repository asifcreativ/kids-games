# 🎮 Kids Games

Simple learning games for young children: letters, numbers, words and more. They run in any browser on a phone, tablet or computer. There's nothing to install and no ads.

**▶ Play: https://asifcreativ.github.io/kids-games/**

## Games

| Game | What it teaches |
|---|---|
| [🎮 Tic Tac Toe](https://asifcreativ.github.io/kids-games/tic-tac-toe.html) | Get three in a row against a friendly robot or a friend |
| [🔢 Number Order](https://asifcreativ.github.io/kids-games/number-game.html) | Drag numbers 1 to 20 into the right order |
| [🦁 Number Zoo](https://asifcreativ.github.io/kids-games/number-zoo.html) | Count animals into their homes |
| [🔊 Number Voice](https://asifcreativ.github.io/kids-games/number-voice.html) | Tap a number to hear it spoken |
| [🗣️ Phonemic Chart](https://asifcreativ.github.io/kids-games/phonemic-chart.html) | Tap English sound symbols and practise pronunciation |
| [🔤 Alphabet Order](https://asifcreativ.github.io/kids-games/alphabet-order.html) | Drag A to Z into order and hear each letter |
| [✨ Spell My Name](https://asifcreativ.github.io/kids-games/my-name.html) | Type a name, then drag its letters into order |
| [🩺 My Body](https://asifcreativ.github.io/kids-games/body-parts.html) | Tap glowing dots to learn body parts |
| [🤔 Think & Guess](https://asifcreativ.github.io/kids-games/think-guess.html) | Listen to an owl's riddles clue by clue, and win stickers |
| [🏪 Toy Shop](https://asifcreativ.github.io/kids-games/toy-shop.html) | Count out toys for animal customers, or buy toys with a limited wallet and save the rest in a piggy bank |
| [🔍 Spot It!](https://asifcreativ.github.io/kids-games/spot-it.html) | Match big and little letters (A ↔ a), recognise numbers 1–20, and pop the right balloons |
| [🦸 Super Rescue](https://asifcreativ.github.io/kids-games/super-rescue.html) | Run and jump as a superhero, find numbers and letters, and save the animals |
| [🏎️ Race Car](https://asifcreativ.github.io/kids-games/race-car.html) | Name the driver, pick a car color, and steer to the right letter or number |

### Spot It! modes

- **👀 Look:** tap a letter to flip it to its partner ("Big B. Little b."). Tap a number to see its word and a ten-frame ("Thirteen! Ten and three.").
- **🎈 Pop:** pop every balloon with the letter or number you hear. The target appears on the screen only after the first wrong pop.
- **🧩 Match:** find the partner letter or the right number among 4 choices. The wrong choices are things that are easy to mix up, like b/d/p/q and 12/15.
- **🎲 Mystery:** a random card appears with no sound. Your child says it out loud, then taps **Check**. Tap **👍 Got it** or **🔁 Again** (which shows the same card again).

Practice focuses on lowercase letters and 11–20 by default, and cards your child misses come up more often. Stars (⭐) are saved in the browser.

## A nicer voice

The games use the device's built-in voice. For a much more natural voice, install Apple's free **Ava (Premium)**. The games pick it automatically.

- **iPad / iPhone:** Settings → Accessibility → Spoken Content → Voices → English → Ava (Premium)
- **Mac:** System Settings → Accessibility → Spoken Content → System Voice → Manage Voices → Ava (Premium)

## Run locally

Every game is a single HTML file, with no build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

## Deploying

The site is published with GitHub Pages from the `main` branch. Pushing to `main` updates the live site within a minute or two.

## License

[MIT](LICENSE)
