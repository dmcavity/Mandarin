# 温故 Wengu

**Flashcards for reading and writing Chinese characters.**

The name comes from Confucius: 温故而知新, "review the old and you will learn the new." That is what the app does — it brings back what you have learned, at the right time, so it stays.

A Mandarin flashcard app for reading and writing the words of HSK levels 1–4: the 1,978 words of HSK 3.0 (the 2025 syllabus) or the 1,208 words of HSK 2.0. It runs in the browser, installs on a phone like a native app, and works offline.

**Open the app:** https://dmcavity.github.io/Mandarin/

## Features

- **HSK 3.0 or HSK 2.0.** Choose the word lists in Settings. Progress is kept per word, so switching back and forth loses nothing. In HSK 3.0, level 4 is split into two decks (words you have already studied and the most common words first), and HSK 2.0 words outside HSK 3.0 levels 1–4 are kept in an **HSK 2.0 only** deck and stay in the daily review. The first time you switch, learned words in your own lists can move to their HSK decks.
- **Two drills for every word.**
  - **Reading 认:** see the characters, recall the pinyin and meaning, then flip the card to check.
  - **Writing 写:** see the pinyin and meaning, write the characters from memory on the screen, then reveal the answer or watch the stroke order animate.
- **Three ratings.** Each answer is rated **Solid**, **Tentative** or **Not learned**, separately for reading and writing. Each deck can be studied in full or filtered to one rating. In a Tentative or Not learned pass, words you already know in the other mode come first.
- **Today's review.** Every Solid word has its own interval and comes back when it is up. Recalling a word stretches its interval (×1.5 by default); forgetting it halves the interval. A newly learned word comes back after 1, 2, 3, 5, 8, 12… days (or, if you choose, on several days in a row first), and no word goes longer than 50 days. Gaps are whole days, rounded up, and reviewing a word early moves its interval part of the way. Each day's review is every word that is due, most overdue first, up to 100 a day per mode. When fewer are due, extras are added from words at least halfway to their due date, making up no more than a quarter of the day's list (adjustable).
- **Words that keep slipping.** A word forgotten three times within six weeks is placed close to similar words that are also in today's review (words that sound alike, share a sound component or a character, or have a related meaning). After forgetting a word, the card asks which character you got wrong and offers characters that sound like it, each with a word you know that uses it; you can also search for the word by English, pinyin or characters. That pair is then kept close together too.
- **Progress.** Four charts, one bar per HSK level:
  - how long your Solid words are remembered, by each word's longest recall (the longest gap between reviews after which you still recalled it);
  - how long since each word was last reviewed;
  - how many times each word has been reviewed;
  - how many times each word has been forgotten after being marked Solid.

  Tap any part of a chart to see how many words it holds and review them.
- **Reading texts.** Short stories and dialogues written from the words of a level, in large type (HSK 3.0 levels 1–3 so far: 10 texts a level, which together use every word of that level). A text opens once 90% of its words are Solid in reading. Tap any word for its pinyin and meaning; show pinyin above no words, only new ones, or all; tap for an English translation or to hear it read aloud; and answer three or four questions at the end.
- **Your own lists and words.** Make lists for a textbook chapter, a topic or anything else, and add words that aren't in HSK 1–4. Progress on a word is shared between your list and its HSK deck.
- **Add words from other apps** (Android). Share a word from Google Translate, a browser or any other app to the app, or copy it and use the **Paste** button on the add-word screen. If only English text arrives, the app looks up the Chinese.
- **Search** by English, pinyin or characters. Words that aren't in the app can be added to a list straight from the dictionary; if a word isn't there either, the app can translate it online or link to MDBG and Google Translate.
- **Pronunciation** using the Chinese voices installed on your device.
- **Character breakdowns** show each part of a character with its pinyin and meaning, and whether it gives the character its meaning or its sound. Breakdowns cover about 9,500 characters, including those in words you add.
- **Example sentences** for every HSK word.
- **Offline.** Everything except the optional online lookups is stored in the app.

## Install

**Android (Chrome):** open the link above, tap ⋮, then **Install app** or **Add to Home screen**. Sharing words from other apps only works once the app is installed.

**iPhone or iPad (Safari):** open the link, tap Share, then **Add to Home Screen**. Sharing from other apps isn't available on iOS; use the Paste button instead.

**Desktop:** the app also runs in any modern browser. Chrome and Edge offer an install button in the address bar.

New versions load automatically the next time the app is opened with a connection.

## Your data

- **Progress stays on your device.** It is stored in the browser's local storage, and the review history in IndexedDB. Nothing is sent to a server.
- **Back up regularly:** **Settings → Data → Back up progress** saves a dated file with every rating, review date and the review history. Clearing the browser's site data, or uninstalling the app, erases progress that hasn't been backed up.
- **Restore** from a backup file through **Settings → Data → Restore from backup**. This is also how to move progress to another device.
- **Online lookups** are optional and can be turned off in Settings. When used, the word is sent to the MyMemory translation service. Stroke data for a character outside the bundled set is fetched from the jsDelivr CDN.

## Files

| File | Contents |
|---|---|
| `index.html` | The whole app: code, styles, HSK 2.0 and HSK 3.0 vocabulary, example sentences, character data and the bundled Hanzi Writer library |
| `sw.js` | Service worker for offline use and updates |
| `manifest.json` | App name, icons, and the share target that lets other apps send words to it |
| `dict.json` | Dictionary used to look up words you add (from CC-CEDICT) |
| `chars.json` | Character breakdowns for characters outside HSK 1–4, loaded when a breakdown needs one (from Make Me a Hanzi and CC-CEDICT) |
| `strokes.json` | Stroke outlines for the 1,142 characters in the app (from hanzi-writer-data) |
| `icon-192.png`, `icon-512.png` | App icons |
| `THIRD-PARTY-NOTICES.md`, `ARPHICPL.TXT` | Credits and licences for the components below |

There is no build step. The files are served as they are.

## Hosting your own copy

1. Fork this repository.
2. In the fork's **Settings → Pages**, publish from the `main` branch, root folder.
3. In `manifest.json`, change `share_target.action` to your own Pages address, e.g. `https://<your-username>.github.io/<repo-name>/`.

## Credits and licences

The app builds on:

- [Hanzi Writer](https://github.com/chanind/hanzi-writer) (MIT);
- stroke data from [hanzi-writer-data](https://github.com/chanind/hanzi-writer-data) and [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) (Arphic Public License);
- Make Me a Hanzi dictionary data (LGPL v3 or later);
- [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict) (CC BY-SA 4.0);
- HSK 2.0 word lists by [clem109](https://github.com/clem109/hsk-vocabulary) and [drkameleon](https://github.com/drkameleon/complete-hsk-vocabulary) (MIT);
- HSK 3.0 word lists by [Gushi](https://gushichinese.com/hsk-3.0/words/1), from the official 考试大纲 (CC BY-SA 4.0), with example sentences largely from [Tatoeba](https://tatoeba.org) (CC BY 2.0 FR);
- word frequencies from [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (CC BY-SA 4.0) and [jieba](https://github.com/fxsjy/jieba) (MIT), used to order HSK 3.0 level 4;
- word frequencies from SUBTLEX-CH (Cai & Brysbaert, 2010).

Full details, including how the stroke data was modified, are in [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md). The same list appears in the app under **Settings → About → Credits & licences**.

`dict.json` is derived from CC-CEDICT and is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), as is the HSK 3.0 word data inside `index.html` (`H3`, `EX3`). `chars.json` is derived from Make Me a Hanzi and CC-CEDICT and is shared under their licences (LGPL v3 or later; CC BY-SA 4.0).

Built with the help of [Claude](https://www.anthropic.com), by Anthropic.
