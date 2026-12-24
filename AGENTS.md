# AGENTS.md

This file is for AI coding agents and new contributors.

## Repo map

- Repo: https://github.com/selnoz/speiain-translator on branch `main`.
- `Speiain Translator.html` is the web app. It is a single file with vanilla HTML, CSS, and JS. It has no build step and no dependencies and it works offline. Its title is "Speiain Translator" and its tagline is "The language of Lika." It translates live as you type. It has a direction select, a Swap button, a Copy result control, and a Clear control. Copy falls back to selecting the text and showing "Press Ctrl+C". It uses a light theme and a dark theme based on prefers-color-scheme. The output region uses aria-live="polite". Translation logic lives in `<script id="core">` in the functions `word()` and `translate()`.
- `Speiain Translator.exe` is a native Windows x64 GUI app of about 20 KB. It uses the Win32 API and Segoe UI and it was built with MinGW-w64 GCC 13. It is the same translator offline. Its source code is not in this repo. Do not try to rebuild or edit the binary. Do not claim the HTML and EXE share code.
- `LICENSE` is the custom Speiain Translator License. Unmodified copies must keep the notice. Modified versions may drop it.
- There are no tests and no CI at present.

## How to run and test

- Open the HTML file in a modern browser to run it. Quote the path because the filename has spaces. For example, open "./Speiain Translator.html" in your browser.
- For a quick check, paste the contents of `<script id="core">` into a Node file and run the round-trip cases below. The snippet below does no fancy extraction. It only calls the functions after you define them.

```js
// Paste the contents of <script id="core"> above these lines, then run this file with node.
const text = "Kima led the nation, fighting for Lika."
const speiain = translate(text, 'E')
console.log(speiain)
console.log(translate(speiain, 'S'))
// Expected output:
// Akim dle eth nnatio, fightvos rfo Alik.
// Kima led the nation, fighting for Lika.
```

- The round trip must return the original text. The full sentence case is "Kima led the nation, fighting for Lika." and it must come back exactly after both directions.

## Translation rules

English to Speiain works per word as follows.

1. The last letter moves to the front. For example, nation becomes nnatio and Hello World becomes Ohell Dworl.
2. Words that end in "ing" keep their order and "ing" becomes "vos". For example, fighting becomes fightvos. The word "ing" alone becomes vos.
3. Any word that contains a digit stays the same. For example, 15 stays 15. One-letter words stay the same. For example, I stays I.
4. Case stays the same. A capitalized word stays capitalized. For example, Kima becomes Akim and Lika becomes Alik. An all caps word stays all caps. For example, NATION becomes NNATIO and RUNNING becomes RUNNVOS.
5. Contractions count as one word. For example, don't becomes tdon'. Punctuation and spacing stay where they are.

Speiain to English reverses the rules. The first letter moves to the end and "vos" becomes "ing".

Invariants:

- The round trip must return the original text.
- Digits are untouched. Any word that contains a digit is left alone.
- Case is preserved.
- One-letter words are unchanged.
- Output is set with `textContent`. Keep it that way and never use `innerHTML` for the output.

## Known quirks

- The HTML contains a leftover `<meta name="claude:search">` tag and a trailing `<script type="module">` that uses `self.claude?.hot` to snapshot form state. It is harmless outside that environment.
- Filenames contain spaces. Quote paths in commands and in links.
- Release asset names differ from repo filenames. The repo files are `Speiain Translator.html` and `Speiain Translator.exe`. The v1.0 release assets are `Speiain.Translator.1.html` and `Speiain.Translator.exe`.

## Conventions

- Keep the HTML a single self-contained file.
- Use no frameworks and make no external requests.
- Keep dark mode and keep the aria-live output.
- Do not change the rules without the author.
- Lore is the author's. Do not invent new lore.

## Release process

- Attach the HTML and EXE to a GitHub release by hand.
- The current release is v1.0 at https://github.com/selnoz/speiain-translator/releases/tag/v1.0
