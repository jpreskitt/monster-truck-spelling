# Monster Truck Spelling

Drive the monster truck over the letters in the dirt to spell each word. Challenge words start with `*`.

## Publish with GitHub Pages
1. Upload `index.html`, `progress.txt` and `README.md` to a GitHub repository.
2. Settings > Pages > Deploy from branch > `main` / root.

## Progress across browsers
- Each browser remembers progress, and the game also reads `progress.txt` next to `index.html` on load.
- A web page cannot write to its own files. On the start screen tap **Save progress file**, then replace `progress.txt` in the repo with the download. **Load progress file** imports a saved copy by hand.

## Notes
- The photo upload button only appears inside Claude. Elsewhere, edit the words on the start screen or in `<textarea id="ta">` in `index.html`.
- Spoken words use the browser's built-in speech. Turn up media volume (and flip the iPhone silent switch).
