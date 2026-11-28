# Spec: Armenian Learn

## Overview
Single-file Armenian language learning site (`index.html`), no build, no auth, `localStorage` persistence.

## Current Behavior
- `W` array holds 31 Armenian words with transliteration and Russian translation.
- Card flips on click: Armenian word front, transliteration + translation back.
- Buttons "Знаю" (mark learned) and "Ещё учу" (skip) advance to next word.
- Progress "Выучено X из Y" stored in `localStorage` under key `armenian-learn-v1`.
- "Сбросить прогресс" clears learned set.

## Constraints
- One file only (`index.html`), no npm/build.
- Tailwind CSS 4 + DaisyUI 5 via CDN only.
- No external fonts or libraries.
- UTF-8, Armenian text as-is.