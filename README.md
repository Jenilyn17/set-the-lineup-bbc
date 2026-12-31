# Set the Lineup
A responsive baseball-themed Bible sorting game built with plain HTML, CSS, and JavaScript. Open `index.html` in a modern browser; no build step is required.

## Gameplay
- Tap an answer in the bench, then tap a numbered lineup position.
- Drag an answer chip onto a lineup position as an alternative.
- Correct answers lock after submission; incorrect answers remain movable.
- One strike is added per incorrect submission, regardless of how many answers are misplaced.
- Three strikes ends the round and reveals the correct order.
- Progress is based on locked answers: 25% first base, 50% second, 75% third, 100% home run.

## WEBP book groups
Old Testament: Torah/Pentateuch (5), Historical Books (12), Poetry and Wisdom (5), Major Prophets (5), Minor Prophets (12).
New Testament: Gospels (4), Pauline Epistles (13), General Epistles (8). Acts and Revelation are shown as one-book study spotlights because they do not form meaningful sorting rounds on their own.

## Add challenges
Add an object to `BIBLE_CHALLENGES` in `lists.js`. Keep its `items` array in the correct order; that array is the answer key.
