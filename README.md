# Le ou La? — French Gender Trainer 🇫🇷

A beginner-friendly iOS web app to learn and memorize the **gender** of everyday French nouns — *le/un* (masculine) vs *la/une* (feminine) — together with their English meanings.

Built as a single self-contained `index.html`, so it runs offline once loaded and installs to your iPhone home screen.

## How we teach gender (the pedagogy)

As a true beginner, the trap is memorizing "chair = chaise" and forgetting it's *une chaise*. So we:

1. **Never separate the noun from its article.** Every word is always shown as `le mur / un mur` and `la chaise / une chaise`.
2. **Colour-code gender** — blue = masculine, pink = feminine — so the gender attaches to a visual memory, not just a rule.
3. **Pair meaning + gender at once** (English ↔ French matching), the way beginners actually need to recall them.
4. **Use your ears** — tap any word to hear it spoken in a **male French voice**, reinforcing the *un/une* sound.
5. **Spiral through three modes**: see it (flashcards) → decide its gender (Le or La?) → recall its meaning (Meaning quiz).

## Features
- 6 themed lessons, ~120 high-frequency nouns (house, kitchen, food, clothing, body, town & nature)
- Flashcards with tap-to-flip and auto-pronunciation
- "Le or La?" gender game with instant, explained feedback
- Meaning multiple-choice quiz
- Male French audio (uses your device's built-in *Thomas* voice on iPhone)
- Progress saved on your device; mastery % per lesson
- Works offline; installable to the home screen (PWA)

## Run it locally
Just open `index.html` in Safari/Chrome. For audio, the first tap on the screen "wakes" the speech engine (iOS requirement).

> **Audio tip for iPhone:** Settings → Accessibility → Spoken Content → Voices → French — make sure a French voice (e.g. **Thomas**) is downloaded for the best male pronunciation.

## Deploy to GitHub Pages (https://dk-augustine.github.io/)

1. Create a repo, e.g. `french-gender-trainer`.
2. Copy `index.html`, `manifest.json`, and (optionally) this `README.md` into the repo root.
3. Push to the `main` branch.
4. In the repo: **Settings → Pages → Source → Deploy from a branch → main / (root)**.
5. Your app will be live at `https://dk-augustine.github.io/french-gender-trainer/`.

To make it your main site (`https://dk-augustine.github.io/`), put `index.html` in the root of the `dk-augustine.github.io` repo instead.

## Versioning
Folder: `20260630_French_Gender_Trainer_v00` — the first version (v00). Future revisions will be saved as v01, v02, … so earlier edited copies are preserved.
