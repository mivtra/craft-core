# Changelog — Mivtra Craft (directory edition)

## 1.4.2

- Plain wording for the directory text policy: no settings or sign-in file names, no shell
  command lines, no system variables. The brand file lives in `mivtra-craft/brand.md` in the
  user's home folder. The rules themselves are unchanged.

## 1.4.1

- The plugin ships no images at all: the icon and the `icon` field in `plugin.json` are removed,
  as the directory requires of a new plugin. The skills are text only.

## 1.4.0

First edition prepared for the Claude plugin directory. Built from the same source as the free
core 1.3.1 (`code`, `design`, `studio`), which stays unchanged at https://github.com/mivtra/craft.

- `studio` generates no audio and no images in this edition. It keeps the whole voice layer (written
  and diacritized spoken scripts, pronunciation table, voice card, timing) and syncs the voiceover
  file the user records. Photos come from the user or from free licensed photo sites.
- `code` describes the full edition without a purchase link.
- Text and images only, as the directory requires: the starter projects stay in the other
  editions, and `code` [TPL] gives the order for building a new product from the rules. The
  backdrop generator ships as `design/assets/backdrops.md`, holding the page in a fenced block.
- `design`: table columns align by content (text at the reading start, numbers, dates and codes
  centered, the header following its cells); status pills share one fixed width; every cell,
  header, pill and badge keeps at least 12 px on each side.
- New `PRIVACY.md` and `SECURITY.md`; `plugin.json` carries the repository, documentation,
  support and privacy links.
