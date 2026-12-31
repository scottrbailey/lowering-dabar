# e-Sword (Android, iPhone and iPad)

[← All apps and modules](README.md)

1. [Install e-Sword](#1-install-e-sword)
2. [Download the modules](#2-download-the-modules)
3. [Add them to e-Sword](#3-add-them-to-e-sword)
4. [Get a lexicon](#4-get-a-lexicon)

These modules are for phones and tablets. _They don't display well in e-Sword on a PC._

## 1. Install e-Sword

- **Android:** [e-Sword in the Play Store](https://play.google.com/store/apps/details?id=net.esword.esword), \$2.99.
- **iPhone:** [e-Sword LT in the App Store](https://apps.apple.com/us/app/e-sword-lt-bible-study-to-go/id634158738), \$3.99.
- **iPad:** [e-Sword HD in the App Store](https://apps.apple.com/us/app/e-sword-hd-bible-study-to-go/id567008119), \$5.99.

Then open it and go through its first-time setup.

## 2. Download the Modules

Open this page on your device and tap the ones you want. Save them to your **Downloads** folder.

| Module                                              | Download                                                                                                 |
|-----------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Berean Transliterated Bible, Level 1 (`BTB-L1`)     | [BTB-L1.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BTB-L1.zip)         |
| Berean Transliterated Bible, Level 2 (`BTB-L2`)     | [BTB-L2.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BTB-L2.zip)         |
| Berean Transliterated Bible, Level 3 (`BTB-L3`)     | [BTB-L3.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BTB-L3.zip)         |
| Berean Reverse Interlinear Bible (`BRI+`)           | [BRI.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BRI.zip)               |
| Berean Forward Interlinear Bible (`BFI+`)           | [BFI.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/BFI.zip)               |
| Bible in a Hebrew Year, 5787, with calendar         | [mjaa-5787.refi](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/mjaa-5787.refi) |
| Bible in a Hebrew Year, 5787, as a daily devotional | [mjaa-5787.devi](https://github.com/scottrbailey/lowering-dabar/releases/download/esword/mjaa-5787.devi) |

Not sure which to choose? See [Choose Your Modules](README.md#2-choose-your-modules).

## 3. Add Them to e-Sword

1. Open a file manager and go to your **Downloads** folder.
2. Unzip each zip file. You will get a file ending in `.bbli`. The interlinears also have `rmac.dcti`, the dictionary that explains their grammar codes. The `mjaa` files aren't zipped.
3. In e-Sword, tap **General** > **Import**, go to your Downloads folder, and select the unzipped files. Long press to select several at once.
4. Tap **Open**.

`rmac.dcti` is the same file in `BRI.zip` and `BFI.zip`, so you only need to import it once.

**To update a module**, download it again and repeat these steps, including `rmac.dcti` for an interlinear.

## 4. Get a Lexicon

Tapping a word opens it in a lexicon. In e-Sword, tap **Download** > **Lexicons** and install at least one for Hebrew and one for Greek, or a combined one: **Strongs**, **Strongs Lite** or **BDB-Thayer**. e-Sword's "dictionaries" are something else: they are for looking up English words.

For Hebrew, we highly recommend the [Ancient Hebrew Lexicon of the Bible](https://www.ancient-hebrew.org/ahlb/) (AHLB). It shows the ancient picture letters, how they form concrete root words, and how other words grow from the same root. Read its introduction first, or watch this short [introduction video](https://www.youtube.com/watch?v=wc1pV8E3L_Q). In e-Sword, the introduction is under **Reference** once you have installed the lexicon.

## Tips

- **Audio:** If you install the Berean Standard Bible (`BSB`), e-Sword will give you a play button. You can play the audio on the `BSB` version, then flip over to one of our modules and read along.
- **Lexicon Compare:** e-Sword is the only app that has a "Lexicon Compare" feature. Setting it to have Strong's or BDB-Thayer on the top and AHLB on the bottom is an incredibly useful feature. There is a picture below.
- **Opening Bible references:** when you click a link to open a Bible reference, it will first load in "popup" mode. You will not be able to open other popups (lexicon, morphology, or translator notes) while in "popup" mode. Click the verse reference on the top of the popup window to load the verse in the Bible window where all features will be available.
- **Bible in a Hebrew Year:** the version with the calendar is under **Reference**, the daily one under **Devotional** (Android) or **Today** (iPhone/iPad). The daily one also works in the desktop version of e-Sword.

`BRI+`:

<img src="images/bri_esword_ot.png" width="540" alt="Genesis 1 in BRI+ in e-Sword"/>

`BFI+` in the Old and the New Testament:

<img src="images/bfi_esword_ot.png" width="540" alt="Genesis 1 in BFI+ in e-Sword"/>

<img src="images/bfi_esword_nt.png" width="540" alt="Mark 1 in BFI+ in e-Sword"/>

Lexicon Compare, with Strong's above the AHLB, and a day of the Bible in a Hebrew Year:

<img src="images/esword_lex_compare.png" width="360" alt="Lexicon Compare in e-Sword"/> 
<img src="images/mjaa_day_esword.jpg" width="360" alt="One day's readings in e-Sword"/>

## Something's Wrong

**A module doesn't show up.** Restart e-Sword. If it is still missing, check that you unzipped the file first: Bibles end in `.bbli`.

**Tapping a word does nothing.** Install a Hebrew and a Greek lexicon (step 4). e-Sword's settings let you choose which one opens.

**Tapping a grammar code finds nothing.** Import `rmac.dcti` from the same download as the Bible. If you have the stock _Robinson's Morphological Analysis Codes_ (RMAC) dictionary installed, you will have to replace it with ours to get the Hebrew morphology definitions.
