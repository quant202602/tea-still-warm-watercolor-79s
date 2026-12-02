# 茶还温着 · 雨中庭院 · 水彩短片

A dependency-free web player for a 79.2-second vertical watercolour short: an old man comes back to a courtyard he has not opened for thirty-odd years, sits down in the rain and drinks tea, remembering a school gate and someone who outran the rain.

**▶ Watch online: <https://quant202602.github.io/tea-still-warm-watercolor-79s/>**

## How it works

| Piece | Role |
| --- | --- |
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame extracted from the master |
| [Release asset `tea_still_warm_79s.mp4`](https://github.com/quant202602/tea-still-warm-watercolor-79s/releases/latest/download/tea_still_warm_79s.mp4) | 736×1312 H.264/AAC master (79.17 s, 34 MB), streamed with HTTP Range requests from GitHub's release CDN |

The video lives as a GitHub **Release asset** (2 GiB per-file limit) instead of inside the repository (100 MiB per-file limit), so the repo stays tiny while GitHub's CDN serves the stream. The page uses `preload="metadata"` and the file is encoded with `+faststart`, so playback starts quickly and seeking works.

## Lyrics (burned in)

《茶还温着》 — 10 lines, Mandarin. Timings are the sung lines, read off the master with faster-whisper large-v3:

| # | 歌词 | Time |
| --- | --- | --- |
| 1 | 门上那张纸 雨打得发白 | 22.6–27.3 |
| 2 | 一笔一划 我认出来 | 28.1–32.2 |
| 3 | 这扇门 三十多年没开 / 今天推开 | 33.6–42.6 |
| 4 | 人生难得几日闲 | 44.6–48.0 |
| 5 | 清茶一壶 把流年煮淡 | 48.1–51.0 |
| 6 | 心宽了 哪儿都是桃源 | 51.1–54.7 |
| 7 | 那年校门很窄 你比雨快 | 55.6–60.9 |
| 8 | 我在门外 站到雨停下来 | 61.2–64.9 |
| 9 | 人间三千事 我忘了一半 | 66.6–72.0 |
| 10 | 茶还温着 雨还没散 | 72.0–76.5 |

The four lines of the original poem are all kept, but re-placed: 人生难得几日闲 and 心宽无处不桃源 sit in the chorus, 清茶一壶煮流年 becomes 清茶一壶 把流年煮淡, and 忘却人间三千事 becomes 人间三千事 我忘了一半 — "I forgot half", because forgetting all of it is not something you can do.

## Structure

| Time | Section |
| --- | --- |
| 0–22.6 | Intro — the notice on the door, no vocal |
| 22.6–42.6 | Verse — the paper, the handwriting, the door pushed open |
| 42.6–54.7 | Chorus — 人生难得几日闲 |
| 54.7–64.9 | Bridge — the narrow school gate, the rain |
| 64.9–79.2 | Chorus reprise — 茶还温着, instrumental tail |

## Production

* **Stills:** a fixed watercolour-and-ink style (cold-press paper, grey-green and ochre, a lot of white), one still per shot.
* **Animation:** each still animated image-to-video in ComfyUI on a GTX 1080 (8 GB), 736×1312, 24 fps.
* **Assembly:** the 8-shot sequence was cut to 55.94 s / 1340 frames, then slowed 1.41935× to 79.4 s with `minterpolate` (mci/aobmc) back to 24 fps, so the rain falls slowly enough to read.
* **Lyrics:** written for the 87-character / 10-line budget — the model sets its own tempo from lyric density, so 10 lines gives ~87 BPM and the timing is a consequence of the line count, not a caption instruction.
* **Music:** MiniMax Music 3 (int8) in ComfyUI 0.42.0 — 90 s request (seed 71123, 30 steps, cfg 1.7, top_k 50, euler/simple, 79 minutes wall clock), trimmed to 0–79.4 s with a 2.6 s fade from 76.8 s, normalised to −15.6 LUFS / −1.5 dBTP.
* **Subtitles:** `lyrics.ass`, burned with libass — Noto Serif CJK SC 46 px, white with a 2.0 px black outline, lower third, 250 ms fades.
* **Encode:** 736×1312 H.264 (crf 18) + AAC 44.1 kHz, `+faststart`.

## Notes

* The song does not end because the model ended it — MiniMax Music 3 always runs to the requested length and never emits its end token, so the cut at 79.4 s is an editorial one, placed after the last sung line at 76.1 s.
* All imagery and music are AI-generated; the characters are fictional.
