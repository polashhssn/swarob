# swarob

A Bangla keyboard for Android — phonetic typing, fixed Bangla layouts,
and English, in one small app.

**swarob 1.0** · package `com.anower.banglakeyboard` ·
minSdk 24 · target/compileSdk 34 · plain Java, no external libraries

## Privacy

- **Your typing never leaves the phone.** No analytics, no
  telemetry, no ads. The `INTERNET` permission is used for one
  thing only: the settings app asks GitHub at most once a day
  whether a newer release exists (you can also tap *Check for
  updates* in About). Nothing about you or your typing is sent,
  and the app never downloads or installs updates itself — it
  opens the release page in your browser.
- The only other permission is `RECORD_AUDIO`, asked for the first
  time you tap the mic. Voice typing uses the phone's own speech recognition
  engine (Google's), so speech goes to that engine — never to us.
- Learned words and clipboard history stay on the device, in
  app-private storage. Password fields are never learned from, and
  suggestions/clipboard chips never show there.

## Features

- **Layouts:** phonetic Bangla (type `ami banglay likhi`, get
  আমি বাংলায় লিখি), জাতীয়, প্রভাত, বর্ণমালা, and English QWERTY.
  Any subset can be enabled; the space bar shows the current layout.
- **Assamese & indigenous languages** (Settings → Layout, off by
  default): অসমীয়া phonetic (র→ৰ, ওয়→ৱ), চাকমা (Chakma script),
  মারমা (Myanmar script), সাঁওতালি (Ol Chiki), সিলেটি নাগরি
  (Syloti Nagri), মণিপুরী (Meitei Mayek), ম্রো (Mro script),
  Kokborok (বাংলা) phonetic in Bengali script (Tripura
  orthography: `bwta` → বৗতা, `awng` → অৗঙ, `'` → ʼ), and
  হাজং phonetic (Bengali script). Languages written in Latin
  letters (Kokborok Roman, Garo/A·chik) are typed on the
  English layout — long-press `.` there for the Garo middle
  dot `·`. Own-script key labels use subset Noto fonts
  (SIL OFL 1.1, see NOTICE.md) so they render even on phones
  whose system font lacks the script.
- **Number row** above the keys is off by default (Settings →
  Preferences to turn it on).
- **Suggestions:** 56,308 Bangla words (including regional/dialect
  forms and Banglish loanwords such as trash → ট্র্যাশ and
  banking → ব্যাংকিং, with ংক/ঙ্ক spelling variants offered) and 20,000
  English words. Suggestions appear only after you start typing a
  word, the correct spelling comes first, and what you typed is
  never force-changed. Words you use are learned on-device
  (manageable in the personal dictionary page).
- **Number pad:** standard phone-style pad (1-2-3 on top) in English
  or Bangla digits. It opens automatically in number, phone, PIN
  and date/time fields, and returns to letters in text fields.
- **Symbols:** two symbol pages with ৳ and the Bangla signs
  ঁ ং ঃ ৎ; backspace stays in the same place on every page.
- **Top bar:** tools normally, your last copied item large in the
  middle after copying, suggestions while typing. The logo toggles
  the tools bar; the grid icon opens the app panel.
- **Clipboard** history (text and images, sensitive clips excluded),
  **emoji** panel (3,537 emoji with skin-tone variants grouped
  into one cell each, recent row), **text editor** panel
  (select/copy/paste/cursor), **voice typing** (Bangla/English,
  continuous), undo, floating and one-handed modes, resizing.
- **Themes:** 6 preset themes (light + dark), your own background /
  key / text / action colours, key shape and border, live preview.
- **Editor-aware action key:** Search in search fields, Send/Go/Done
  where the app asks for them, Enter in normal and multiline fields.
- Fast two-thumb typing: second-finger presses register while the
  first finger is still down, and there are no dead gaps between
  keys.

## Build

With Android Studio or a normal machine with internet:

    ./gradlew assembleDebug

This produces a debug-signed APK. For a release build use
`./gradlew assembleRelease` with your own signing configuration.

> **Signing key:** no keystore is included in this repository, and
> none should ever be committed. Keep your keystore private and
> backed up — Android only accepts updates signed with the same key.

## Tests

Host-side unit tests live in `tools-test/` (plain Java, no Android
needed). They cover phonetic mapping, fixed layouts, dictionaries,
suggestions, number pad and auto-pad field detection, symbol pages,
editor actions, touch handling, themes, update-check version
comparison/throttling and data integrity. Example:

    javac -encoding UTF-8 -d /tmp/swarob-test \
      app/src/main/java/com/anower/banglakeyboard/NumberPadLogic.java \
      tools-test/NumberPadLogicTest.java
    java -cp /tmp/swarob-test com.anower.banglakeyboard.NumberPadLogicTest

## Data sources

Dictionary word lists were built from open sources only:
FrequencyWords (OpenSubtitles frequency lists, CC-BY-SA) and
Kaikki/Wiktextract Bengali headwords (Wiktionary, CC-BY-SA), plus
hand-written regional, Banglish and verb-form entries
(`tools-data/expand_dictionary.py`,
`tools-data/add_banglish_words.py`). Emoji data comes from the
Unicode emoji test file.

The phonetic scheme follows the widely used Avro Phonetic
conventions created by OmicronLab (rules reimplemented here from
scratch; no Avro/OpenBangla code or dictionary data is included —
OpenBangla Keyboard is GPL-3.0 and its data was not copied, and
the iAvro autocorrect data, MPL-1.1 in its forks, was likewise
not copied; see `NOTICE.md`).

## License

No license has been chosen yet. Until one is added, all rights are
reserved by the author — please ask before reusing the code.
