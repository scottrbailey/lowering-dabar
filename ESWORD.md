# e-Sword (Android, iPhone and iPad)

[← All apps and modules](README.md)

1. [Install e-Sword](#1-install-e-sword)
2. [Download the modules](#2-download-the-modules)
3. [Add them to e-Sword](#3-add-them-to-e-sword)
4. [Get a lexicon](#4-get-a-lexicon)

These modules are for phones and tablets. They don't display well in the desktop version of e-Sword.

## 1. Install e-Sword

- **Android:** [e-Sword in the Play Store](https://play.google.com/store/apps/details?id=net.esword.esword), $2.99.
- **iPhone and iPad:** [e-Sword in the App Store](https://apps.apple.com/us/app/e-sword-lt-bible-study-to-go/id634158738), $3.99.

Then open it and go through its first-time setup.

## 2. Download the Modules

Open this page on your device and tap the ones you want. Save them to your **Downloads** folder.

| Module | Download |
|---|---|
| Berean Transliterated Bible, Level 1 | [BTB-L1.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BTB-L1.zip) |
| Berean Transliterated Bible, Level 2 | [BTB-L2.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BTB-L2.zip) |
| Berean Transliterated Bible, Level 3 | [BTB-L3.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BTB-L3.zip) |
| Berean Reverse Interlinear Bible (`BRI+`) | [BRI.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BRI.zip) |
| Berean Forward Interlinear Bible (`BFI+`) | [BFI.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BFI.zip) |
| Bible in a Hebrew Year, 5787, with calendar | [mjaa-5787.refi](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/mjaa-5787.refi) |
| Bible in a Hebrew Year, 5787, as a daily devotional | [mjaa-5787.devi](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/mjaa-5787.devi) |

Not sure which to choose? See [Choose Your Modules](README.md#2-choose-your-modules).

## 3. Add Them to e-Sword

1. Open a file manager and go to your **Downloads** folder.
2. Unzip each zip file. You will get a file ending in `.bbli`. The interlinears also have `rmac.dcti`, the dictionary that explains their grammar codes. The `mjaa` files aren't zipped.
3. In e-Sword, tap **General** > **Import**, go to your Downloads folder, and select the unzipped files. Long press to select several at once.
4. Tap **Open**.

`rmac.dcti` is the same file in `BRI.zip` and `BFI.zip`, so you only need to import it once.

**To update a module**, download it again and repeat these steps, including `rmac.dcti` for an interlinear. If you still have `BSRB`, the old version of `BRI+`, delete it once `BRI+` is working.

## 4. Get a Lexicon

Tapping a word opens it in a lexicon. In e-Sword, tap **Download** > **Lexicons** and install at least one for Hebrew and one for Greek, or a combined one: **Strongs**, **Strongs Lite** or **BDB-Thayer**. e-Sword's "dictionaries" are something else: they are for looking up English words.

For Hebrew, we highly recommend the [Ancient Hebrew Lexicon of the Bible](https://www.ancient-hebrew.org/ahlb/) (AHLB). It shows the ancient picture letters, how they form concrete root words, and how other words grow from the same root. Read its introduction first, or watch this short [introduction video](https://www.youtube.com/watch?v=wc1pV8E3L_Q). In e-Sword, the introduction is under **Reference** once you have installed the lexicon.

## Tips

- **Compare Bibles:** show `BRI+` and `BFI+` together to see the same verse in English and in the original word order.
- **Bible in a Hebrew Year:** the version with the calendar is under **Reference**, the daily one under **Devotional** or **Today**. The daily one also works in the desktop version of e-Sword.

<!-- SCREENSHOT: BRI+ and BFI+ in Compare -->

<img src="images/mjaa_day_esword.jpg" width="360" alt="One day's readings in e-Sword"/>

## Something's Wrong

**A module doesn't show up.** Restart e-Sword. If it is still missing, check that you unzipped the file first: Bibles end in `.bbli`.

**Tapping a word does nothing.** Install a Hebrew and a Greek lexicon (step 4). e-Sword's settings let you choose which one opens.

**Tapping a grammar code finds nothing.** Import `rmac.dcti` from the same download as the Bible. Older copies don't have our Hebrew codes.
