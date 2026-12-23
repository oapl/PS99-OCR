# PS99-OCR
Wanted to make a highly tailored OCR for Pet Simulator 99 for easier macro creation. Inspired mainly from [Descolada's OCR](https://github.com/Descolada/OCR). While, it may not be the best performatively, it was the best in my heart. 😘

For the purposes of making this as accurate as can be, I'll continue to test my PS99 OCR against other alternatives, and continue to attempt to identify known fonts used by PS99 as well.

<p><img src="images/booth.png" width="760" alt="A row of items in a booth. The prices 978m, 1.28m, 72m, 848m, 5.6m and 750k are read as 978,000,000, 1,280,000, 72,000,000, 848,000,000, 5,600,000 and 750,000."></p>

**OCR** turns a picture of text into text a program can use. A macro only sees the screen as pixels, so without it there's no way to know what a price or a timer says. General OCR has to cope with every font and language. This one only has to know one game: its fonts, its words and the way it writes numbers.


## What it reads

| On screen | Function | What the macro gets |
|---|---|---|
| <img src="images/read-price.png" width="95" alt="1.28m"> | `Price()` | `1280000` |
| <img src="images/read-count.png" width="81" alt="x2105"> | `Count()` | `2105` |
| <img src="images/read-timer.png" width="148" alt="Back in 2:41"> | `Timer()` | `161` (seconds) |
| <img src="images/read-progress.png" width="119" alt="1.89k/2.5k"> | `Progress()` | have `1890`, need `2500` |
| <img src="images/read-pick.png" width="164" alt="Lucky Eggs X"> | `Pick()` | `Lucky Eggs X`, chosen from a list of names |
| <img src="images/read-find.png" width="112" alt="Yes!"> | `Find()` | `Yes!` and its position, ready to click |
| <img src="images/read-text.png" width="152" alt="Evolve Pets"> | `Text()` | `Evolve Pets` |

Lists of the game's names are included for `Pick()` and `Find()`: 3,946 pets, 557 eggs, 527 items, 177 enchants and more.


## Compared with general OCR

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/comparison-dark.png">
  <img src="images/comparison-light.png" width="700" alt="PS99 OCR compared with general OCR. Text read correctly: PS99 OCR 85%, PaddleOCR 91%, Tesseract 55%, Capture2Text 38%. Time to read one screenshot: 0.2, 2.1, 1.0 and 2.0 seconds. Wrong price given when part of it is hidden: 0%, 55%, 42% and 44%.">
</picture>
</p>

* **Made for the game's fonts:** reads far more than Tesseract and Capture2Text, and comes close to PaddleOCR.
* **Fast:** about 11 times faster than PaddleOCR and Capture2Text, and 5 times faster than Tesseract.
* **Won't guess a price:** if part of a price is hidden, `Price()` stays blank instead of giving a wrong one.
* **Small:** one 1.4 MB DLL and one AHK file, nothing else to install.

The 85% is for finding and reading text anywhere on the screen. Telling it where to look works better: of 93 numbers on those same screenshots, `Count()` got 88 right, left 5 blank and got none wrong.

PaddleOCR is still better at loosely cropped text, and at player names, which use a different font.

<details>
<summary>All the numbers, and how it was tested</summary>

**Right answers**

| | Booth prices (397) | Menus and signs (260) | Loosely cropped lines (302) | Lines on full screenshots (302) |
|---|---:|---:|---:|---:|
| **PS99 OCR** | 395 | 258 | 261 | 256 |
| PaddleOCR small | 396 | 257 | 289 | 274 |
| PaddleOCR medium | 397 | 259 | 288 | 278 |
| PaddleOCR tiny | 367 | 230 | 231 | 218 |
| Tesseract | 330 | 207 | 212 | 166 |
| Capture2Text | 297 | 169 | 169 | 115 |

**Speed and wrong prices**

| | Time per line | Time per screenshot | Wrong prices from 300 part-hidden ones |
|---|---:|---:|---:|
| **PS99 OCR** | 3 ms | 0.18 s | 0 |
| PaddleOCR small | 30 ms | 2.1 s | 164 |
| PaddleOCR medium | 113 ms | 6.1 s | 174 |
| PaddleOCR tiny | 7 ms | 0.36 s | 161 |
| Tesseract | 21 ms | 0.98 s | 127 |
| Capture2Text | 38 ms | 2.0 s | 132 |

* **Scoring:** right means the same number, or the wanted words are in the text. Capitals, spaces and stray marks don't count against anyone.
* **Pictures:** the last two columns of the first table come from 39 screenshots that weren't used to build PS99 OCR, and their right answers were written down before looking at any engine's. The booth prices, menus and signs were used while tuning it, so those columns are a little kind to it.
* **Lines:** picked at random from the text that the PS99 OCR and PaddleOCR finders located, leaving out cut-off and overlapping text.
* **Player names** above heads aren't in the tables. On full screenshots PS99 OCR read 4 of 28 and PaddleOCR small 27.
* **Prices:** the part-hidden ones use `Price()`, which leaves unclear prices blank. On the 397 whole prices it got 385 right, left 12 blank and got none wrong. Plain `Text()` has no such check and got 176 of the 300 wrong.
* **Numbers in known spots:** 93 of the loosely cropped lines are single numbers. `Count()` got 88 right and left 5 blank. PaddleOCR small got 91 right, medium 92, tiny 78, Tesseract 74 and Capture2Text 59.
* **Versions:** PS99 OCR 1.1.0, [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 3.8.0 (PP-OCRv6 models, ONNX Runtime), [Tesseract](https://github.com/tesseract-ocr/tesseract) 5.3.4 (tessdata_best), [Capture2Text](https://capture2text.sourceforge.net/) 4.6.3.
* **Settings:** the ones that read the most. PaddleOCR small got the screenshots at double size. Tesseract and Capture2Text got cleaned pictures, with only the bright letters inside the dark outline left. Without the cleaning they read 136 and 69 of the 302 lines on full screenshots.
* **Times** are averages from a slow two-core cloud machine without a graphics card, so use them to compare engines. Cleaning the pictures isn't included.

</details>


## How it works

**1. Find the text.** A small neural network looks at the screen and marks where the text is.

<p><img src="images/find.png" width="600" alt="Four buttons in a menu, with a box around each line of text on them: Trading, Terminal, Mailbox, Fishing, World, Grow your, Pet!"></p>

**2. Read it.** A second one reads each line, letter by letter. It gives a few guesses and how sure it is of each.

**3. Check it against the game's fonts.** For prices, and any number it isn't sure of, it redraws the best guesses in the game's own fonts and compares them with the screen. The closest match wins. A real example:

| | | How sure | Match |
|---|---|---:|---:|
| On screen | <img src="images/check-screen.png" width="216" alt="1:20:41:37"> | | |
| First guess | <img src="images/check-guess-1.png" width="216" alt="120:41:37"> | 54% | 65% |
| Second guess | <img src="images/check-guess-2.png" width="216" alt="1:20:41:37"> | 21% | **77%** |

The first guess missed a colon. The second one fits the screen better, so the answer is `1:20:41:37`.

**4. Answer, or stay blank.** If nothing fits well enough, the answer is blank. The macro can then look again instead of acting on a wrong number.

Both networks learned mostly from made-up game text: the game's words and numbers, drawn in its fonts on top of real screenshots. `PS99 OCR Collector.ahk` saves real text it wasn't sure about while you play, so the next version can learn from that too.


## Fonts

Pet Sim 99 uses the following (known so far) fonts. The share is out of about 15,000 text labels in the game.

| Font | Looks like, and where it's used | Share |
|---|---|---:|
| [Fredoka One](https://www.fontsquirrel.com/fonts/fredoka) | <img src="images/font-fredoka-one.png" width="240" alt="Quests 0123456789 in Fredoka One"><br>Quests, timers, menus, buttons, most signs | 59% |
| [Poppins ExtraBold](https://fonts.google.com/specimen/Poppins) | <img src="images/font-poppins-extrabold.png" width="240" alt="x0123456789 % in Poppins ExtraBold"><br>Number of items in a booth, chances such as 8.2% | 18% |
| [Poppins Bold](https://fonts.google.com/specimen/Poppins) | <img src="images/font-poppins-bold.png" width="240" alt="0123456789 kmbt in Poppins Bold"><br>Prices of items in the Plaza, amounts, small menu text | 18% |
| [Poppins Black](https://fonts.google.com/specimen/Poppins) | <img src="images/font-poppins-black.png" width="240" alt="Rare 0123456789 in Poppins Black"><br>Tags such as Rare and Golden, red badges on tabs | 1% |
| [Fuzzy Bubbles Bold](https://fonts.google.com/specimen/Fuzzy+Bubbles) | <img src="images/font-fuzzy-bubbles.png" width="240" alt="VIP Only! 0123456789 in Fuzzy Bubbles Bold"><br>A few signs, such as "VIP Only!" | under 1% |

* **Learned so far:** the first four.
* **Also in the game:** tags on RNG auras use more than 20 other fonts, such as Bangers, Creepster and Josefin Sans. Player names use Roblox's own font.
* **Colors:** about 7 in 10 labels are white. Outlines are mostly black (`#000000`), then `#2D2D2D` and `#5A5A5A`.


## Using it

Needs [AutoHotkey v2](https://www.autohotkey.com/) (64-bit). Put `PS99OCR.ahk` and `PS99OCR.dll` next to your macro, and the `names` folder too if you use the lists.

```autohotkey
#Requires AutoHotkey v2.0 64-bit
#Include PS99OCR.ahk

F1:: {
    price := PS99.Price(197, 240, 78, 31)  ; x, y, width, height
    if price = ""
        ToolTip "Not sure"
    else
        ToolTip price " diamonds"
}
```

You don't have to work out the numbers for the box. Run `PS99 OCR Tester.ahk`, hold F1 and drag over some text: it shows what it reads and copies the line of code.

* **Tell it where to look if you can.** Searching the whole window often misses a digit on its own, like a single 5.
* **Check for blank first.** Blank means it isn't sure. Only `Text()` always gives its best guess.
* **Keep the game visible.** Anything covering the text gets read instead.
* **Window size:** positions are for an 800x600 window. Other sizes are scaled.
