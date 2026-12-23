# PS99-OCR
Wanted to make a highly tailored OCR for Pet Simulator 99 for easier macro creation. Inspired mainly from Descolada's OCR.

### Tested Against:
* [Tesseract](https://github.com/tesseract-ocr/tesseract)
* [Capture2Text](https://capture2text.sourceforge.net/) 
* [PaddleOCR](https://github.com/PADDLEPADDLE/PADDLEOCR)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/2ef95996-53d9-42a6-8d53-9c64c640d2aa">
  <img src="images/comparison-light.png" width="700" alt="PS99 OCR compared with general OCR. Text read correctly: PS99 OCR 85%, PaddleOCR 91%, Tesseract 55%, Capture2Text 38%. Time to read one screenshot: 0.2, 2.1, 1.0 and 2.0 seconds. Wrong price given when part of it is hidden: 0%, 55%, 42% and 44%.">
</picture>
# PS99-OCR
Wanted to make a highly tailored OCR for Pet Simulator 99 for easier macro creation. Inspired mainly from Descolada's OCR.

### Tested Against:
* [Tesseract](https://github.com/tesseract-ocr/tesseract)
* [Capture2Text](https://capture2text.sourceforge.net/) 
* [PaddleOCR](https://github.com/PADDLEPADDLE/PADDLEOCR)

| | PS99 OCR | PaddleOCR | Tesseract | Capture2Text |
|---|:---:|:---:|:---:|:---:|
| Text read correctly | **85%** | 91% | 55% | 38% |
| Time to read one screenshot | **0.2 s** | 2.1 s | 1.0 s | 2.0 s |
| Wrong price given when part of it is hidden | **0%** | 55% | 42% | 44% |

* **Made for the game's fonts:** reads far more than Tesseract and Capture2Text, and comes close to PaddleOCR.
* **Fast:** about 11 times faster than PaddleOCR and Capture2Text, and 5 times faster than Tesseract.
* **Won't guess a price:** if part of a price is hidden, `Price()` stays blank instead of giving a wrong one.
* **Small:** one 1.4 MB DLL and one AHK file, nothing else to install.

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
* **Versions:** PS99 OCR 1.1.0, PaddleOCR 3.8.0 (PP-OCRv6 models, ONNX Runtime), Tesseract 5.3.4 (tessdata_best), Capture2Text 4.6.3.
* **Settings:** the ones that read the most. PaddleOCR small got the screenshots at double size. Tesseract and Capture2Text got cleaned pictures, with only the bright letters inside the dark outline left. Without the cleaning they read 136 and 69 of the 302 lines on full screenshots.
* **Times** are averages from a slow two-core cloud machine without a graphics card, so use them to compare engines. Cleaning the pictures isn't included.

</details>

Pet Sim 99 uses the following (known so far) Fonts:
1. Poppins Bold: Prices of items in the Plaza
2. Poppins Extra Bold: # of Items in a booth
3. Fredoka One (Quests, Timers, some signs)

Pet Sim 99 uses the following (known so far) Fonts:
1. Poppins Bold: Prices of items in the Plaza
2. Poppins Extra Bold: # of Items in a booth
3. Fredoka One (Quests, Timers, some signs)
