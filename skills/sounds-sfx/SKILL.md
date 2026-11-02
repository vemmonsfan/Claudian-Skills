---
name: sounds-sfx
description: Find and download free sound effects (音效/拟音/SFX) from Mixkit, Kenney, Freesound, Pixabay. Use for any request to find or add sound effects.
allowed-tools: Bash(python */sounds-sfx/scripts/*)
---
Order: Mixkit (general, wav) → Pixabay (huge catalog, mp3) → Kenney (UI/game packs) → Freesound (rare foley, mp3).

```
S=${CLAUDE_SKILL_DIR}/scripts/sfx.py
python $S mixkit <tag>                    # one English word
python $S kenney [pack]                   # no pack: list packs
python $S freesound "<q>"                 # all CC; non-CC0 needs credit
python $S pixabay "<q>"                   # English query; ranked by ♥likes; Pixabay license, no credit
python $S get <dir> <key>...              # parallel download
```
`--urls` on a search adds preview links for the user to audition.

## Reading the signals

Search hits are what previous listeners left behind, not proof you've heard them. Popularity is a clue, not a fit guarantee:

- Prefer the most-downloaded (Freesound) / highest-♥ (Pixabay) clip that fits the cue, and quote the numbers when proposing it. A high rating count beats a high average on Freesound: ★4.4(380) is stronger evidence than ★4.9(6).
- The uploader's description is the closest thing to listening: "built-in mic" or "made with my mouth" means lo-fi; a named recorder (Zoom, Sound Devices) and a clear source ("cork from a wine bottle") mean you know what you'll get. Reject clips whose description shows a different source than the cue, however popular.
- Popularity says nothing about fit: a widely downloaded "thud" can be a 3 s cinematic rumble. Check the duration, and measure with ffmpeg (tail length, where the energy sits) before trusting a top hit. Use `--urls` when the user wants to audition candidates.
- Licenses: CC0 is free; BY needs a credit (`get` prints `credit <author>`); avoid BY-NC for anything commercial. Pixabay needs no credit; Mixkit follows its free license; Kenney is CC0.

## Runtime

- Use `python3` where available; on Windows only `python` may exist — switch the commands accordingly.
- Freesound caps ~80 KB/s per connection: put all keys in one `get`.
- Pixabay is behind Cloudflare; the script auto-uses a curl_cffi venv in ~/.cache/sfx-sources/venv (built on first call). Results come ranked by likes (♥, ↓ = downloads) across `--pages` (default 3 × 20) relevance pages: prefer the highest-♥ clip that fits the cue, and say the ♥ count when proposing it. If it starts returning 403, Cloudflare tightened — fall back to WebFetch on the search page for titles.
