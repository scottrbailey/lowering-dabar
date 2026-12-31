# MyBible MP (Android, Windows, Mac, Linux and Web)

[← All apps and modules](README.md)

1. [Install MyBible MP](#1-install-mybible-mp)
2. [Add our modules](#2-add-our-modules)
3. [Or import the files yourself](#3-or-import-the-files-yourself)
4. [Set up the display](#4-set-up-the-display)

> **Get the right app.** These modules are for MyBible **MP**. They don't work in the older app named just "MyBible", which is the one in Apple's App Store. MyBible MP for iPhone and iPad is [coming, but not out yet](https://mybible.zone/).

## 1. Install MyBible MP

It is free on all of them:

- **Android:** [MyBible MP](https://play.google.com/store/apps/details?id=ua.mybible.mp) in the Play Store
- **Windows, Mac and Linux:** [MyBible's download page](https://mybible.zone/mp/download/)
- **In your browser:** [mp.mybible.zone](https://mp.mybible.zone), with nothing to install

## 2. Add Our Modules

Give MyBible our list once, and our modules show up in its **Modules** window with all the others.

1. Copy this link:

   ```
   https://raw.githubusercontent.com/scottrbailey/lowering-dabar/main/mybible.registry.json
   ```

2. From the main menu (vertical bar along the left edge of the screen), tap **Modules**, then **Extra module registries**.
3. Tap **+** and paste the link. Tap **Check** to see what's in the list, close it, and tap **Add**.
4. Go back and tap **Modules**. Open the ⋮ menu and tap **From extra registries only**.
5. Open **Bible modules** and **Dictionaries**, tap a module, then **Download**.

| Module | Listed under |
|---|---|
| Berean Reverse Interlinear Bible (`BRI+`) | Bible modules |
| Berean Forward Interlinear Bible (`BFI+`) | Bible modules |
| Bible in a Hebrew Year (`mjaa-5787`) | Dictionaries |
| Ancient Hebrew Lexicon of the Bible (`AHLB`) | Dictionaries |

Not sure which to choose? See [Choose Your Modules](README.md#1-choose-your-modules). The transliterated Bibles (`BTB`) aren't available for MyBible.

### Get a Lexicon

Tapping a word opens it in a Strong's lexicon. The grammar explanations come with our Bibles, but you need a lexicon for the words themselves.

For Hebrew, we highly recommend the [Ancient Hebrew Lexicon of the Bible](https://www.ancient-hebrew.org/ahlb/) (`AHLB`) by Jeff A. Benner, which is in our list with his permission. It shows the ancient picture letters, how they form concrete root words, and how other words grow from the same root. Read its introduction first, or watch this short [introduction video](https://www.youtube.com/watch?v=wc1pV8E3L_Q). The introduction is under **About this lexicon**, at the bottom of every entry.

`AHLB` is only for Hebrew. For Greek, install another Strong's lexicon from the same **Modules** window. To see MyBible's own modules again, turn off **From extra registries only**.

## 3. Or Import the Files Yourself

Skip this if you added our list. If the list doesn't work for you, download the files on your device:

| Module | Download |
|---|---|
| Berean Reverse Interlinear Bible (`BRI+`) | [BRI.mybible.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/mybible/BRI.mybible.zip) |
| Berean Forward Interlinear Bible (`BFI+`) | [BFI.mybible.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/mybible/BFI.mybible.zip) |
| Bible in a Hebrew Year, 5787 | [mjaa-5787.mybible.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/mybible/mjaa-5787.mybible.zip) |
| Ancient Hebrew Lexicon of the Bible (`AHLB`) | [AHLB.bundle.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/mybible/AHLB.bundle.zip) |

1. From the main menu, tap **Import data**, go to your Downloads folder and select the zip file. No need to unzip.
2. MyBible will give you a summary of how many modules will be installed or updated. Continue and restart.

**Don't unzip and rename the files.** MyBible names a module after its file, and uses the name to match the footnotes to the Bible.

## 4. Set Up the Display

Turn these on in MyBible's settings:

- **Interlinear format**, **Strong's numbers** and **Explanations**, for the interlinear itself
- **Footnotes**, for the translators' notes
- **Subheadings**, for section headings and links to parallel passages
- **Jesus' words**, to show the words of Christ in color

`BRI+` and `BFI+`, with the lexicon open below the text:

<img src="images/bri_mybible_nt.png" width="360" alt="Matthew 5 in BRI+ in MyBible"/> <img src="images/bfi_mybible_ot.png" width="360" alt="Genesis 1 in BFI+ in MyBible"/>

`BRI+` with **Interlinear format** turned off:

<img src="images/bri_ni_mybible_ot.png" width="360" alt="Genesis 1 in BRI+ in MyBible, with the Hebrew in the line"/>

## Tips

- **Tap a word** to open it in your lexicon. An explanation of its grammar (morphology) is at the top.
- **Links in the headings** need a double tap.
- **How a word sounds:** MyBible's settings can add lines with the pronunciation and a short meaning. They are for the word's dictionary form, which can differ from the word in the verse.
- **In `BFI+`**, brackets mark words the translators added, a dash marks a word that isn't translated on its own, and … marks a word whose English is under another word.
- **Bible in a Hebrew Year:** open the menu, tap **Open dictionary window** and choose `mjaa-5787`.

## Something's Wrong

**The footnotes are missing.** Turn on **Footnotes**. If they are still missing, download or import the module again.

**Everything is on one line.** Turn on **Interlinear format**.

**Tapping a word does nothing.** Install a Strong's lexicon.

**Verses such as Matthew 17:21 are empty.** That is on purpose. The Berean Standard Bible leaves them out of the text.
