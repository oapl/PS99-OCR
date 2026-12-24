# PS99-OCR

An OCR specifically made for Pet Simulator 99. Trained on the known fonts that PS99 uses instead of attempting to be a global interpreter. 

About 11 times faster than PaddleOCR and Capture2Text, and 5 times faster than Tesseract. 

It reads the whole game, not just the Plaza: quests, timers, chests, machines, menus, inventory and events.

## How To Use

Needs [AutoHotkey v2](https://www.autohotkey.com/) (64-bit). Put `PS99OCR.ahk` and `PS99OCR.dll` next to your macro, and the `names` folder too if you use the lists.

```autohotkey
#Requires AutoHotkey v2.0 64-bit
#Include PS99OCR.ahk

F1:: {
    left := PS99.Timer(362, 272, 96, 26)  ; x, y, width, height
    if left = ""
        ToolTip "Not sure"
    else
        ToolTip "The chest is back in " left " seconds"
}
```
Run `PS99 OCR Tester.ahk`, hold F1 and drag over some text: it shows what it reads and copies the line of code. The box doesn't have to be exact, it finds the text inside it.

**NOTE:**
* Only `Text()` guesses and shows what it read no matter what. Everything else will say "Blank" if it's not sure.
* `PS99.Last.sure` is the confidence rating of the last read, from 0 to 1. At 0.9 or higher, it's right about 99% of the time.
* `PS99.Last.line` is what it thought it saw, even if it said "Blank".
* Don't have other software over the ROBLOX window. It _will_ read that as well.

## Function Examples

| On screen | Function | What the macro gets |
|---|---|---|
| <img src="<img width="336" height="75" alt="read-timer" src="https://github.com/user-attachments/assets/440a8aa5-9b43-46e3-ba10-ed9f9eb8a262" />
" width="112" alt="Back in 4:11"> | `Timer()` | `251` (seconds) |
| <img src="<img width="336" height="75" alt="read-timer" src="https://github.com/user-attachments/assets/206347b8-a9d9-447e-9f28-daf401f2e977" />
" width="104" alt="672/850"> | `Progress()` | have `672`, need `850` |
| <img src="<img width="609" height="60" alt="read-quest" src="https://github.com/user-attachments/assets/7f2732fe-a145-4d24-9e7a-008a397ae1a8" />
" width="200" alt="Hatch 30 of your best eggs"> | `Number()` | `30` |
| <img src="<img width="216" height="84" alt="read-count" src="https://github.com/user-attachments/assets/3ece2b13-ace4-45ca-95ec-015ff1f944d9" />
" width="72" alt="7.37b"> | `Count()` | `7370000000` |
| <img src="<img width="174" height="87" alt="read-items" src="https://github.com/user-attachments/assets/dbab7998-5bd1-4a8e-aab4-2f357abf6672" />
" width="58" alt="x2755"> | `Count()` | `2755` |
| <img src="<img width="174" height="87" alt="read-items" src="https://github.com/user-attachments/assets/a6568cc3-aaec-45dd-987a-c84956806d0a" />
" width="109" alt="Fuse Pets"> | `Find()` | `Fuse Pets` and its position, ready to click |
| <img src="<img width="585" height="69" alt="read-pick" src="https://github.com/user-attachments/assets/97c79fe9-2f70-4484-933e-cf651063d0b8" />
" width="195" alt="Huge Triumphant Eagle"> | `Pick()` | `Huge Triumphant Eagle`, chosen from a list of names |
| <img src="<img width="537" height="72" alt="read-text" src="https://github.com/user-attachments/assets/993151aa-b6c9-4f44-82d0-829cad8d29a7" />
" width="179" alt="3x HUGE CHANCE!"> | `Text()` | `3x HUGE CHANCE!` |
| <img src="<img width="285" height="123" alt="read-price" src="https://github.com/user-attachments/assets/2d1d49f3-cad3-48d0-815a-ab1dea7354f0" />
" width="95" alt="1.28m"> | `Price()` | `1280000`, for booths |

## How Well It Reads

Tested on 1,091 pieces of text from 188 screenshots, with loose boxes around them on purpose, plus 397 booth prices. None of them were used for practice.

| What | Such as | Read right |
|---|---|---:|
| Quests and progress | `Use 5 Tier III Potions`, `672/850` | 100% |
| Booth prices | `1.28m` | 99% |
| Diamonds, coins and item counts | `7.37b`, `x2755`, `999+` | 98% |
| Timers | `Back in 4:11`, `2:36`, `1387 Days` | 95% |
| Names, menus, buttons and signs | `Huge Triumphant Eagle`, `Fuse Pets` | 91% |

The hardest ones left are tiny timers under boosts, tilted signs and other players' names.

## Fonts

Pet Sim 99 uses the following (known so far) fonts.  

Despite the fact that they almost all look *exactly* the same, painfully, they are not. And that's not just a guess, it's from the client's decompiled code of the game. Acknowledging this painfully annoying fact does help the OCR reading accuracy and performance.  

| Font | Looks like, and where it's used | Share |
|---|---|---:|
| [Fredoka One](https://www.fontsquirrel.com/fonts/fredoka) | <img src="https://github.com/user-attachments/assets/3211fa3e-0a90-4741-827a-a4e52d8e3593" width="240" alt="Quests 0123456789 in Fredoka One"><br>Quests, timers, menus, buttons, most signs | 59% |
| [Poppins ExtraBold](https://fonts.google.com/specimen/Poppins) | <img src="https://github.com/user-attachments/assets/bcf036d9-458c-4b4d-bf3e-9a227d747611" width="240" alt="x0123456789 % in Poppins ExtraBold"><br>Item counts, timers under boosts, chances such as 8.2% | 18% |
| [Poppins Bold](https://fonts.google.com/specimen/Poppins) | <img src="https://github.com/user-attachments/assets/3535eb23-bf00-4718-a260-bcf31bfcc2f0" width="240" alt="0123456789 kmbt in Poppins Bold"><br>Diamonds, coins, prices, small menu text | 18% |
| [Poppins Black](https://fonts.google.com/specimen/Poppins) | <img src="https://github.com/user-attachments/assets/326843d6-a077-4d95-a97d-7edf908afcf4" width="240" alt="Rare 0123456789 in Poppins Black"><br>Tags such as Rare and Golden, red badges on tabs | 1% |
| [Fuzzy Bubbles Bold](https://fonts.google.com/specimen/Fuzzy+Bubbles) | <img src="https://github.com/user-attachments/assets/8f90cc30-e87c-46e8-82fe-88d8b5a989f7" width="240" alt="VIP Only! 0123456789 in Fuzzy Bubbles Bold"><br>A few signs, such as "VIP Only!" | under 1% |

