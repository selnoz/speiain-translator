# Speiain Translator

The language of Lika. Translate between English and Speiain as you type.

![Speiain Translator](https://github.com/user-attachments/assets/a4e29c65-62e6-4dad-b5de-0feb4b96caf6)

## Download and run

Get the latest release here: [Speiain Translator v1.0](https://github.com/selnoz/speiain-translator/releases/tag/v1.0)

The release names the files Speiain.Translator.1.html and Speiain.Translator.exe.

You can run the translator in two ways. You do not need to install anything.

**HTML version.** Open `Speiain Translator.html` in any modern browser. It works offline. It has no build step and no dependencies.

**Windows version.** Open `Speiain Translator.exe` on Windows 10 or Windows 11 on x64. Double-click the file to run it. Windows SmartScreen may warn you because the file is unsigned. Click "More info" and then click "Run anyway" if you want to run it.

<!-- TODO: screenshot of the Windows app -->

## How to use

You type in the input box and you see the result as you type. You have four controls.

1. **Direction select.** Pick English to Speiain or Speiain to English.
2. **Swap.** Move the output into the input and flip the direction.
3. **Copy result.** Copy the output. If copy fails, the text is selected and you see "Press Ctrl+C".
4. **Clear.** Empty the input and the output.

The app uses a light theme or a dark theme based on your system setting. The output is announced to screen readers as it changes.

## How translation works

Translation works word by word. Punctuation and spacing stay where they are.

1. The last letter moves to the front. For example, nation becomes nnatio and Hello World becomes Ohell Dworl.
2. Words that end in "ing" keep their order and "ing" becomes "vos". For example, fighting becomes fightvos. The word "ing" alone becomes vos.
3. Any word that contains a digit stays the same. For example, 15 stays 15. One-letter words stay the same. For example, I stays I.
4. Case stays the same. A capitalized word stays capitalized. For example, Kima becomes Akim and Lika becomes Alik. An all caps word stays all caps. For example, NATION becomes NNATIO and RUNNING becomes RUNNVOS.
5. Contractions count as one word. For example, don't becomes tdon'.

Speiain to English works in reverse. The first letter moves to the end and "vos" becomes "ing".

| English | Speiain |
| --- | --- |
| nation | nnatio |
| Hello World | Ohell Dworl |
| fighting | fightvos |
| Kima | Akim |
| Lika | Alik |
| don't | tdon' |
| 15 | 15 |
| I | I |
| NATION | NNATIO |
| RUNNING | RUNNVOS |

Full sentence example: "Kima led the nation, fighting for Lika." becomes "Akim dle eth nnatio, fightvos rfo Alik." It translates back to the exact same sentence.

## About Speiain

Speiain is the language of Lika In my upcoming HOI4 mode that was used in World of Nations on our Minecraft World. People in Lika first spoke Konish. In 1437 Kima led a civil war against Tinti, also known as Konland. Near the coast of Lika, Tagnian sailors whose ships had wrecked in a storm joined his army, and their languages mixed during and after the war to become modern Speiain. Kima made Kimagrad his new capital, and Speia, Seawa, and Seawaria are the Speiain-speaking nations. The fuller history belongs to the author, Lezpllz.

## Project files

| File | What it is |
| --- | --- |
| Speiain Translator.html | The web app. It is a single file with vanilla HTML, CSS, and JS. It works offline with no build step. |
| Speiain Translator.exe | The Windows app. It is a native Windows x64 GUI app of about 20 KB. It uses the Win32 API and Segoe UI. Its source code is not in this repo. |

## Credits

- Code: Lezpllz (@selnoz). (With Claude entirely)
- Docs: saint (@debug-cli). Vibe coded with unknown model

## License

Free to use under the [Speiain Translator License](LICENSE). Unmodified copies must keep the credit to Lezpllz. Modified versions do not need to credit the author. The license is based on MIT and was inspired by Lezpllz's own rules for the project.
