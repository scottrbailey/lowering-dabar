# MyBible MP (Android)

[← All apps and modules](README.md)

1. [Install MyBible MP](#1-install-mybible-mp)
2. [Download the modules](#2-download-the-modules)
3. [Add them to MyBible](#3-add-them-to-mybible)
4. [Set up the display](#4-set-up-the-display)

> **Get the right app.** These modules are for MyBible **MP**. They don't work in the older app named just "MyBible", which is the one in Apple's App Store. MyBible MP for iPhone and iPad is [coming, but not out yet](https://mybible.zone/).

## 1. Install MyBible MP

Get it from [mybible.zone](https://mybible.zone/), which has links to the Play Store and a direct download. It is free.

## 2. Download the Modules

Open this page on your device and tap the ones you want. Save them to your **Downloads** folder.

| Module | Download |
|---|---|
| Berean Reverse Interlinear Bible (`BRI+`) | [BRI.mybible.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/mybible/BRI.mybible.zip) |
| Berean Forward Interlinear Bible (`BFI+`) | [BFI.mybible.zip](https://github.com/scottrbailey/lowering-dabar/releases/download/mybible/BFI.mybible.zip) |
| Bible in a Hebrew Year, 5787 | [mjaa-5787.dictionary.SQLite3](https://github.com/scottrbailey/lowering-dabar/releases/download/mybible/mjaa-5787.dictionary.SQLite3) |

Not sure which to choose? See [Choose Your Modules](README.md#2-choose-your-modules). The transliterated Bibles (`BTB`) aren't available for MyBible.

## 3. Add Them to MyBible

1. Unzip the Bibles. Each has two files, such as `BRI+.SQLite3` (the Bible) and `BRI+.commentaries.SQLite3` (its footnotes).
2. Import both files into MyBible. The reading plan isn't zipped, so import it as it is.
3. If you don't have a Strong's lexicon in MyBible, install one. The grammar explanations come with our Bibles.

**Don't rename the files.** MyBible names a module after its file, and uses the name to match the footnotes to the Bible.

**To update a module, delete the old one first**, then import the new one. Otherwise MyBible keeps showing the old name and description.

## 4. Set Up the Display

Turn these on in MyBible's settings:

- **Interlinear format**, **Strong's numbers** and **Explanations**, for the interlinear itself
- **Footnotes**, for the translators' notes
- **Subheadings**, for section headings and links to parallel passages
- **Jesus' words**, to show the words of Christ in color

<!-- SCREENSHOT: BRI+ in MyBible MP -->
<!-- SCREENSHOT: BFI+ in MyBible MP, Old Testament -->

## Tips

- **Tap a word** to open it in your lexicon. An explanation of its grammar is at the top.
- **Links in the headings** need a double tap.
- **`BRI+`** shows how each word sounds, but not the Hebrew or Greek letters. For those, use `BFI+`. MyBible has room for only one extra line.
- **In `BFI+`**, brackets mark words the translators added, a dash marks a word that isn't translated on its own, and … marks a word whose English is under another word.
- **Bible in a Hebrew Year:** open the menu, tap **Open dictionary window** and choose `mjaa-5787`.

## Something's Wrong

**The footnotes are missing.** Turn on **Footnotes**, and check that you imported the `.commentaries.SQLite3` file under its original name.

**Everything is on one line.** Turn on **Interlinear format**.

**Tapping a word does nothing.** Install a Strong's lexicon.

**Verses such as Matthew 17:21 are empty.** That is on purpose. The Berean Standard Bible leaves them out of the text.
