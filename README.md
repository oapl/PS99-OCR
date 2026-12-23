# PS99-OCR
I wanted to make a highly tailored OCR for Pet Simulator 99 for easier macro creation. Also one that wouldn't make me wanna kill myself. _(looking at you, **Tesseract**)_

About 11 times faster than PaddleOCR and Capture2Text, and 5 times faster than Tesseract.

## Example of How it Reads/Saves Data

| On screen | Function | What the macro gets |
|---|---|---|
| <img src="https://github.com/user-attachments/assets/db3711af-dc54-4fbb-87d8-5ec8e4806c37" width="95" alt="1.28m"> | `Price()` | `1280000` |
| <img src="https://github.com/user-attachments/assets/f1804f57-de47-4ab0-8774-1774c9921faa" width="81" alt="x2105"> | `Count()` | `2105` |
| <img src="https://github.com/user-attachments/assets/49da29f9-23b4-4cb3-a19d-e2e2b9b87dcc" width="148" alt="Back in 2:41"> | `Timer()` | `161` (seconds) |
| <img src="https://github.com/user-attachments/assets/6c88a40b-41df-4c08-9d59-ec52dd784399" width="119" alt="1.89k/2.5k"> | `Progress()` | have `1890`, need `2500` |
| <img src="https://github.com/user-attachments/assets/4e5935f3-5315-4262-a691-ffdfa77892ef" width="164" alt="Lucky Eggs X"> | `Pick()` | `Lucky Eggs X`, chosen from a list of names |
| <img src="https://github.com/user-attachments/assets/1839d27b-ac26-4c0e-8d20-2dfce591c69e" width="112" alt="Yes!"> | `Find()` | `Yes!` and its position, ready to click |
| <img src="https://github.com/user-attachments/assets/a52fbad4-bc77-4a01-a5bd-8d1dfcf5952c" width="112" alt="Evolved Pets"> | `Text()` | `Evolve Pets` |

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
<img width="552" height="92" alt="font-poppins-extrabold" src="https://github.com/user-attachments/assets/8f90cc30-e87c-46e8-82fe-88d8b5a989f7" />

## Fonts

Pet Sim 99 uses the following (known so far) fonts. The share is out of about 15,000 text labels in the game.

| Font | Looks like, and where it's used | Share |
|---|---|---:|
| [Fredoka One](https://www.fontsquirrel.com/fonts/fredoka) | <img src="https://github.com/user-attachments/assets/3211fa3e-0a90-4741-827a-a4e52d8e3593" width="240" alt="Quests 0123456789 in Fredoka One"><br>Quests, timers, menus, buttons, most signs | 59% |
| [Poppins ExtraBold](https://fonts.google.com/specimen/Poppins) | <img src="https://github.com/user-attachments/assets/bcf036d9-458c-4b4d-bf3e-9a227d747611" width="240" alt="x0123456789 % in Poppins ExtraBold"><br>Number of items in a booth, chances such as 8.2% | 18% |
| [Poppins Bold](https://fonts.google.com/specimen/Poppins) | <img src="https://github.com/user-attachments/assets/3535eb23-bf00-4718-a260-bcf31bfcc2f0" width="240" alt="0123456789 kmbt in Poppins Bold"><br>Prices of items in the Plaza, amounts, small menu text | 18% |
| [Poppins Black](https://fonts.google.com/specimen/Poppins) | <img src="https://github.com/user-attachments/assets/326843d6-a077-4d95-a97d-7edf908afcf4" width="240" alt="Rare 0123456789 in Poppins Black"><br>Tags such as Rare and Golden, red badges on tabs | 1% |
| [Fuzzy Bubbles Bold](https://fonts.google.com/specimen/Fuzzy+Bubbles) | <img src="https://github.com/user-attachments/assets/8f90cc30-e87c-46e8-82fe-88d8b5a989f7" width="240" alt="VIP Only! 0123456789 in Fuzzy Bubbles Bold"><br>A few signs, such as "VIP Only!" | under 1% |

