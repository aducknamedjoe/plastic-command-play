# Game audio

`manifest.json` maps each sound hook (the list is `AUDIO_HOOKS` in `src/audio/hookMeta.ts`) to its
files; a hook with several plays one at random. `sources.json` says where each file came from:
`1998` (the original Army Men sounds, CC0, packed by `tools/extract/audio_pack.py`), `made`
(synthesised here), `recorded` (the Voice Booth), or `stock` (a downloaded sound, with its
title, author, URL and licence).

A hook with no files of its own plays its stand-in's (`STAND_IN` in `hookMeta.ts`: the field gun
the tank's boom, the dig order "Yes, Sir!") till it has one; the calls and the battle music are
silent till recorded.

## Replacing sounds

1. Open the Voice Booth (title screen). For each hook, **Rec** a take or **File** to import a
   stock sound (WAV, MP3, OGG, FLAC) and fill in its credits (the licence is required).
   Looping hooks (engines, rotor, footsteps, fire, music) are kept whole and their ends joined.
2. **Download all** (or a single hook's zip).
3. `npm run audio:apply -- <the zip>` (`--dry` to see what it would do). It puts the files here,
   deletes the ones they replace, updates `manifest.json` and `sources.json`, and rewrites
   `public/assets/CREDITS_audio.md`. With ffmpeg installed, one-shots and music ship as OGG plus
   an MP3 for browsers without OGG (their WAV masters go to `tools/audio/masters/`); loops stay WAV.

Don't hand-edit these files over a replaced hook: re-running `npm run audio` re-copies the 1998
sounds only for hooks that `sources.json` doesn't mark as recorded or stock.
