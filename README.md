# NoPop Word Wander (Android)

A family-friendly word game for Android: swipe through the letter wheel to
find hidden words and fill the crossword. Wander from sunny beaches to the
stars. **40 travel levels across 5 zones.** Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Word Wander is part of the NoPop family; every NoPop title keeps this promise.

## Features

- **40 levels in 5 travel zones** (8 levels each): Sunny Beach, Jungle Trail,
  Desert Dunes, Snowy Peaks and Star Voyage. Letter wheels grow from 4 to 7
  letters and crosswords from 4 to 6 target words as you progress. Finish a
  level to unlock the next; locked levels are greyed out with a lock. Each
  level earns up to ★★★, and progress, stars and best scores are saved
  on-device. Any unlocked level can be replayed at any time — there are no
  lives or energy timers, and no way to lose.
- **Swipe or tap**: drag through the wheel letters and release to try a word,
  or tap letters one by one and press the tick. Dragging back over the
  previous letter undoes it. A shuffle button mixes the wheel, and free hints
  reveal one letter at a time.
- **Bonus words**: every level hides extra bonus words worth bonus points.
  Find at least half of them with no hints for ★★★; using at most one hint
  still earns ★★.
- **Real crosswords**: target words cross each other on shared letters, so
  finding one word can reveal letters in another.
- **Look & feel**: a glossy menu and level select with stars and locks, a
  small dimmed corner HUD (level, words found, bonus words, score) and a
  feedback strip above the wheel — no popups in the middle of the screen
  during play. The pause screen only appears when you tap pause; the
  level-complete screen appears only after the last word is found.
- **Touch-first**: pointer-based swipe/tap input, haptic feedback, and
  synthesized sounds with a mute toggle. No external assets; fully offline.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```


## Install

[Download WordWander-v1.0.apk](https://github.com/minhasar/word-wander-android/releases/download/v1.0/WordWander-v1.0.apk) on your phone and open it. Android may ask you to
allow installs from your file manager/browser once.

## How to play

1. Tap **Play** to continue your journey, or pick any unlocked level from
   **Levels**.
2. **Swipe** through the letters in the wheel and let go to try a word, or
   **tap** letters one by one and tap ✓. Words need at least 3 letters, and
   each wheel letter can be used once per word.
3. Found words fill the crossword. Extra words that are not in the crossword
   count as **bonus words** for bonus points.
4. Stuck? Tap 🔀 to shuffle the wheel, or 💡 for a free hint that reveals
   one letter. Hints cap your stars, so save them for three-star runs.
5. Find every crossword word to complete the level and unlock the next stop.
