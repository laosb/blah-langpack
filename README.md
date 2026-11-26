# Blah language packs

Translations served by Blah DCs.

- `webk`: Telegram Web K client (languages declare `"pack_aliases": ["web"]` in `info.json` so Web K's `web` and `webk` requests resolve to the same pack).
- `webk_bfb`: Blah feedback widget platform (holds only keys used by the widget; custom widget keys start with `Bfb`).

Each language lives at `<platform>/<lang>/`, with `info.json` and one directory per
key. Plain strings use `value`; plurals use `zero`, `one`, `two`, `few`, `many`
and `other` (required). Text is UTF-8 with one final newline.

Publish versions with tags `<platform>-<lang>-v<N>` (for example `webk-zh-hans-v1` or `webk_bfb-en-v1`).
See [the language-pack guide](https://docs.blahim.com/guides/language-packs/).
