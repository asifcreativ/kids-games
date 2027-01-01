# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A collection of browser games for young children. There is no build step, package manager, bundler, linter, or test suite: every game is one self-contained `.html` file with its CSS in a `<style>` block and its JS in a `<script>` block. The only external resource is the Nunito font from Google Fonts.

## Running

Open any `.html` file in a browser, or serve the folder so the pages behave as they would when hosted:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/` (the `index.html` hub). Check changes by hand in a browser, including touch or mobile emulation, since kids mostly play on tablets and phones.

## Architecture and conventions

- **Hub + games.** `index.html` is the home page: three groups (Adventures, Letters, Numbers) of `.card` links, one per game. Each card has a pastel `--bg` color, a hand-drawn inline SVG icon (`viewBox="0 0 120 96"`), and a short name only, because the players can't read much. When adding a game: create `<game>.html`, add a card to the right group in `index.html`, and update the game count in its `<footer>` ("N games · …").
- **Back navigation.** Every game has a fixed "← All Games" link to `index.html` in the top-left. Its markup isn't consistent yet (inline style in some files, a `.back-hub` class or `#back` id in others), but it should look the same in every game.
- **Code is duplicated, not shared.** Each file has its own copy of the helpers below. A change to one of these behaviors (such as the voice fix in commit 28b1398) has to be made in every game that uses it. Use `grep` to find all the copies.
  - **Speech:** a `speak(text, rate, pitch)` function built on `speechSynthesis`. The voice is chosen in this order: en-US voice with "premium" in its name or `voiceURI` (Apple's downloadable voices, e.g. "Ava (Premium)") → "enhanced" → `Google US English` → `Samantha` → local en-US → any en-US → any English. Defaults are rate ≈0.88 and pitch 1.0. Voices load asynchronously, so the code handles `voiceschanged`/`onvoiceschanged`. Use the version in `super-rescue.html` for new work (Think & Guess, Tic Tac Toe, Toy Shop, Number Train, Number Zoo, Letter Caterpillar, Sound Fishing, Momo's Good Day, Me and My Home, Race Car and Spot It! have the same one): it speaks each line as one utterance for smoothness, uses a cancellation token, and takes an `onDone` callback with a backstop timer so the next step waits for speech to finish. `spot-it.html` also shows a tip to install Ava (Premium) when no such voice is found. `letter-caterpillar.html`, `super-rescue.html` and `race-car.html` speak the child's name, so they say it only with on-device voices (`localService`); online voices such as Google US English send the text to a server. The letter "A" is the exception and is spoken as a separate utterance (`|A|` marker), because TTS reads "A" inside a sentence as "uh".
  - **Sound effects:** generated with the Web Audio API (`playTone`, `soundCorrect`, `soundWrong`, `soundWin`) using a lazily created `AudioContext`. There are no audio files.
  - **Drag and drop:** `toy-shop.html`, `number-train.html`, `letter-caterpillar.html`, `good-day.html` and `body-parts.html` use pointer events (`pointerdown` on the tray, `pointerup` on the document) and a `position:fixed` copy of the element (`#ghost`; `good-day.html` moves the food itself), so one drop always counts once. A tap works too. Do not use the HTML5 drag API.
  - **Taps:** handlers for both `touchstart` and `click` guard against firing twice on mobile.
- **Style.** Large rounded cards, emoji used as artwork, bright gradients, bouncy CSS transitions, and responsive sizing with `clamp()`. Keep text short and big, because the players can't read much yet. Spoken feedback carries most of the instructions.

## Repo notes

- `specs/` is gitignored (private planning notes and voice transcriptions). Don't commit it.
