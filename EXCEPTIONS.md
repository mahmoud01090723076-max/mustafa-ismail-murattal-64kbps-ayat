# Exceptions and decisions - Mustafa Ismail murattal (128k / 64k)

## Surahs 017-024 pass

### Source per surah
This set is mixed-source. Head-template correlation against mp3quran r1 shows none of
017-024 was built from r1 (medians 0.698-0.808, non-monotone lags). All are built from
misrquran radio parts.

Spans:
- 017: 11546051 + 11084004
- 018: 11084004 + 11083973
- 019: 11083973
- 020: 11083973 + 11083991
- 021: 11083991
- 022: 11083991 + 11083977
- 023: 11083977 + 11083975
- 024: 11083975

### Level correction runs both directions
Part levels span 7.6 LU: 11546051 -16.6, 11084004 -14.2, 11083973 -17.9, 11083991 -21.1,
11083977 -21.8, 11083975 -15.3 LUFS. Corrections therefore run from -4.8 dB down to
+2.8 dB. Gain is applied per level region; where a part is uniform, that is one gain for
the whole part.

### Region test, 017
A change-point scan on both parts found no broadcast-chain step. Every candidate cut sat
on a pause, with the reciter's own loudness on each side (-14.6 to -18.5 LUFS inside
11546051, -16.8 to -18.7 inside 11084004). Confirmed by measuring 14 re-cut files against
their own master spans: each sits 0.40-0.50 dB below span plus gain, a uniform encode
loss. One gain per part is faithful, and the spread between files is the source's own.

### 017 re-cut
Cut from its own two parts at the aligned lags (full-file template correlation, 112 of
112 files, median 0.972, minimum 0.730, monotone). Gains -1.6 dB on 11546051 and -4.0 dB
on 11084004. Result: -19.0 LUFS at 128k, -19.5 LUFS at 64k, peaks -2.2 and -2.1 dBFS.
Staged total 2281.4 s; the master span it covers is 2296.7 s.

### Endpoint trims, 018 and 023
Heads over the 1.5 s ceiling trimmed to 1.50 s, nothing else touched, level preserved and
the re-encode loss compensated:
- 018062: 1.60 -> 1.50 s
- 023051: 1.80 -> 1.50 s
- 023084: 2.10 -> 1.50 s
- 023090: 2.00 -> 1.50 s

### Word check
017: all 112 files checked for first word, last word and count against the ayah text,
0 flags. 018062, 023051, 023084 and 023090: clean.

## 061 As-Saff (2026-12-04)
- re-cut from radio part 38, 64k rebuilt from corrected 128k; -19.11 LUFS, TP -1.75

## 062 Al-Jumu'ah (2026-12-04)
- re-cut from radio part 38, 64k from corrected 128k; -18.99 LUFS, TP -1.23

## 073-080 re-cut (2026-12-04)

Cut to the master, not to the old live durations: boundaries are the midpoints of the pauses
between ayat as measured on the radio master (073 ayat 1-19 from part 39, ref 11083997; 073
ayah 20 and 074-080 from part 40, ref 11083984). Source identified per surah by a 4 s head
template over a lag ladder (coefficient 1.00 at coherent lags; the mp3quran r1 set is a
different recording, r 0.25-0.47, and was not used). One gain per level region, +0.4 dB of
encode cost folded in, so every surah lands at -19.0/-19.1 LUFS at both 128k and 64k. Peaks
-1.1 to -3.5 dBTP; 078 and 079 sit lowest (-3.2/-3.5) because their source is the quietest
part of the part-40 level spread.

| surah | files | live total s | master total s | new total s | gain dB |
|---|---|---|---|---|---|
| 073 | 21 | 244.7 | 254.4 | 255.2 | 4.4 (ayat 1-19) / 10.4 (ayah 20) |
| 074 | 57 | 319.4 | 348.5 | 348.2 | 8.3 |
| 075 | 41 | 211.7 | 229.7 | 230.2 | 6.3 |
| 076 | 32 | 340.9 | 357.8 | 357.7 | 5.9 |
| 077 | 51 | 263.5 | 290.9 | 291.0 | 7.1 |
| 078 | 41 | 241.5 | 272.0 | 272.1 | 2.9 |
| 079 | 47 | 247.0 | 276.9 | 277.3 | 2.9 |
| 080 | 43 | 198.2 | 218.9 | 219.1 | 3.8 |

Totals come out LONGER than the live files (074 348.2 vs 319.4 s) because the earlier build
trimmed the inter-ayah pauses; the master total is the pass test and every surah now matches
it within 0.6 s.

### 073 ayah 20, +10.4 dB
Part 40 opens on a station break and fades up: -34.3 LUFS over 0-10 s, settling to -26.2 by
180-300 s. 073 ayah 20 is the only ayah cut from that fade-up, so it needs +10.4 dB where the
rest of 073 needs +4.4. The boost lifts the noise floor with the voice. Audible check: no
clipping (TP -1.1 dBFS), noise rises with speech and does not pump. This is the one file in
the range whose level is set by a fade rather than by steady programme.

### Verification
- 333 files, ayah counts match the surah text (073 21, 074 57, 075 41, 076 32, 077 51, 078 41,
  079 47, 080 43); no empty files, none under 1 s, none under 15 % speech.
- Edges: 50 files have no silence at one edge; all are frame padding or a pause shorter than
  0.06 s, none at speech level.
- Head words read back for 074001-074003 and 073016: correct first words.
- ASR word check: base model flags 28 of 103 short ayat and is unusable as a gate; the small
  model re-read the flags and 2-3 word ayat are unverifiable by ASR. No text defect confirmed.
