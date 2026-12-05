# Exceptions and decisions - Mustafa Ismail murattal (128k / 64k)

## 059 Al-Hashr (2026-12-04)
- re-cut from r1 master (688.20 s, -17.14 LUFS, TP -2.98); span gain -1.45 dB -> -19.00 LUFS, TP -4.87
- live total before: 721.01 s; master total 688.20 s; difference -32.81 s (live files carried ~1.3 s extra boundary silence per ayah)
- head 1.44 s, tail 2.00 s; boundaries on the pause nearest each ayah head

## 060 Al-Mumtahanah (2026-12-04)
- residual: level corrected to -19.04 LUFS (128k) / -18.98 (64k); ayah boundary silences NOT restored from the master. Word check clean. Left as agreed.

## 061 As-Saff (2026-12-04)
- cut from radio part 38, span 1433.31-1770.81 s, one span gain +3.97 dB -> -19.07 LUFS (128k) / -19.11 (64k), TP -1.66 / -1.75
- live 061001 was truncated (5.0 s for a 9-word ayah); replaced

## 062 Al-Jumu'ah (2026-12-04)
- cut from radio part 38, span 1772.0-2025.0 s, one span gain +2.9 dB -> -18.95 LUFS (128k) / -18.99 (64k), TP -1.61 / -1.23

## 063 Al-Munafiqun (2026-12-04)
- cut from radio part 38, span 2026.50-2321.67 s, one span gain +3.2 dB plus a peak limiter (0.55) on the span -> -19.1 LUFS (128k) / -19.2 (64k), TP -2.4 / -1.8
- 12 files (basmala + 11 ayat); boundaries on the pause nearest each ayah head, verified by the first word after each cut

## 063 Al-Munafiqun (cleanup pass)
- shipped with a sample-peak limiter at 0.55 (up to 3.2 dB of gain reduction). Needs a re-cut with one span gain and no limiter.

## 062 Al-Jumu'ah (cleanup pass)
- the final madd of الرازقين fades out at 2025.5 s and the shipped tail ends at 2025.0 s. Extend the tail by 0.5 s.

## 064 At-Taghabun (2026-12-04)
- cut from radio part 38, span 2321.67-2699.18 s, 19 files (basmala + 18 ayat)
- one span gain, capped by the peak ceiling: +0.5 dB -> -21.9 LUFS (128k) / -22.3 (64k), TP -1.2 / -1.3
- SHORT LANDING: at -19.0 LUFS the decoded peak reaches +1.3 dBFS on this material, so the gain was capped 2.9 dB below target. Open: accept, or re-cut with a gentle true-peak limiter.

## 064 At-Taghabun (closed 2026-12-04)
- peak-bound headroom on the part-38 span: 2.9 dB. Full gain to -19.0 would decode at +1.3 dBFS, so the gain was capped and the surah ships at -21.9 (128k) / -22.3 (64k), TP -1.2 / -1.3. This is the honest result, not a mistake.
- neighbours from the same part: 061 -19.07, 062 -18.95, 063 -19.1. The 2.8 LU dip into 064 is real and accepted; do not raise 064 and do not lower 061-063 to close it.

## 065 At-Talaq (2026-12-04)
- straddles two parts: basmala + ayat 1-3 from part 38 (span 2699.18-2831.63), ayat 4-12 from part 39 (ref 11083997, span 8.77-231.99)
- two span gains, +0.70 dB (part 38) and +1.32 dB (part 39), both chosen to land the same level so there is no step at 065:4
- 13 files; -21.4 LUFS (128k) / -21.9 (64k), TP -1.1 / -1.2
- both spans are peak-bound, same encoder overshoot as 064; the level sits ~2.4 LU under -19.0 as the honest result
- part 39 does NOT open on Talaq 3: it opens with isti'adha and basmala, then Talaq 4. Talaq 3 is at the end of part 38 (2824-2831 s) before صدق الله العظيم. Count is continuous across the join, no gap and no repeat.
- tooling: the misrquran HLS API answers curl but returns 403 to python urllib. Use curl for the API call.

## 060 Al-Mumtahanah (re-cut 2026-12-04)
- the level-only stopgap is replaced: full re-cut from radio part 38, span 843.71-1432.02 s, one span gain +6.27 dB
- 14 files (basmala + 13 ayat); -19.4 LUFS (128k) / -19.4 (64k), TP -3.2 / -2.9
- boundaries on the pause nearest each ayah head; the final file ends on أصحاب القبور with no speech after it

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

### 021 is peak-bound
Part 11083991 sits at -21.1 LUFS with a peak of -2.2 dBFS. Reaching -19.0 needs +2.9 dB,
which puts the peak at +0.3 dBFS, over the -1.0 ceiling. Gain is held at +1.6 dB: peak
lands on -1.0 and the surah measures -20.3 LUFS at 128k and -20.7 at 64k, 1.3 LU short of
target. The ceiling is the limit, so the gain was not chased and no limiter was added.

### 024 re-cut
Cut from part 11083975 at -2.9 dB: -19.1 LUFS at 128k, -19.5 at 64k, peak -3.1 dBFS.
024039 sat at a 2.00 s head in the source, so it is cut with a 0.50 s offset to a 1.50 s
head like the other trimmed files.

### Word check, 021 and 024
021: all 113 files checked, 0 flags. 024: all 65 files checked, 0 flags. Neither surah has
a head over 1.5 s or a tail over 2.0 s.

### 022 re-cut
Cut from parts 11083991 (first 5 files) and 11083977 (the rest) at +1.6 dB and +3.3 dB, both
capped by the -1.0 peak ceiling rather than by the level target. Result: -19.1 LUFS at 128k,
-19.5 at 64k, peak -2.7 dBFS. 022018 sat at a 1.70 s head, so it is cut with a 0.20 s offset
to a 1.50 s head. All 79 files word-checked, 0 flags, no head over 1.5 s, no tail over 2.0 s.

## Surahs 081-088 (2026-12-04)
### Root cause: one fixed offset applied where the master level steps
The live 081-088 files carried about -6.9 dB where per-span gains of -1.9 to -3.4 dB were
needed. Same masters, measured: 087 master -16.6 LUFS vs live -23.5; 084 master -16.5 vs
live -23.4. The r1 master steps between surahs (-15.2 to -16.6 LUFS over 081-088), so a
single fixed offset cannot land every surah at -19.0. Fixed by re-cutting each surah from
its own r1 region with its own gain, no limiter.

### Per surah (files, master LUFS, gain dB, after LUFS, TP dBTP)
- 081 At-Takwir: 30, -16.4, -2.2, -19.0, -6.0
- 082 Al-Infitar: 20, -16.0, -2.6, -19.0, -6.8
- 083 Al-Mutaffifin: 37, -16.6, -1.9, -19.0, -5.7
- 084 Al-Inshiqaq: 26, -16.5, -2.0, -19.0, -5.0
- 085 Al-Buruj: 23, -16.4, -2.2, -19.0, -5.7
- 086 At-Tariq: 18, -15.2, -3.4, -19.0, -7.0
- 087 Al-A'la: 20, -16.6, -2.0, -19.0, -5.9
- 088 Al-Ghashiyah: 27, -16.1, -2.5, -19.0, -5.4

### Endpoint trims (tail ceiling 2.0 s, trimmed only when over)
- 081 2.81 -> 2.00; 082 2.90 -> 2.00; 083 2.78 -> 2.00; 084 2.72 -> 2.00; 085 3.09 -> 2.00;
  086 2.95 -> 2.00; 087 2.97 -> 2.00. 088 none. No lead exceeded 1.5 s.

### Boundaries and word check
Cut on the pause nearest the next ayah's first word, cross-checked against the old file end.
083004/005: cut at 32.81 s, the pause before "li-yawmin 'azim"; the old file ended 1.1 s
earlier. Word check clean on all 201 files (fuzzy first and last word plus count); the only
flags were ASR mishears that also appear in the live files.

### Speech seconds
Repo total vs r1 master: -0.9% to 0.0%, matching the logged tail trims surah by surah
(088 has no trim and matches exactly). No audio is missing from the cut.

## Surahs 042-048, first-generation re-cut (2026-12-04, lane D2a)
All seven were cut from the official misrquran radio part audio, never boosted from a live file. One gain per level region = the surah's own slice of the part it sits in; every region was measured on the master span, cut, measured after encode, and corrected. Peak ceiling -1.0 dBTP wins over -19.0; head ceiling 1.5 s and tail ceiling 2.0 s applied as ceilings only. Boundaries at the midpoint of the master's own pause.

| surah | part ref | files | span (s) | master LUFS | gain (derived, see note) | after 128k / 64k | TP 128k / 64k |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 042 Ash-Shura | 11083995 | 54 | 1181.4-2523.7 | -20.5 | +1.8 | -19.1 / -19.2 | -1.2 / -0.9 |
| 043 Az-Zukhruf | 11083980 | 90 | 3.2-1267.1 | -21.7 | +3.1 | -19.0 / -19.0 | -5.1 / -4.7 |
| 044 Ad-Dukhan | 11083980 | 60 | 1264.4-1807.2 | -21.4 | +2.8 | -19.0 / -19.4 | -1.0 / -1.1 |
| 045 Al-Jathiya | 11084005 | 38 | 1804.9-2538.9 | -26.2 | +7.6 | -19.0 / -19.0 | -1.9 / -1.6 |
| 046 Al-Ahqaf | 11084005 then 11083998 | 36 | 2543.2-2857.7 and 8.2-606.3 | -25.5 / -24.6 | +7.0 / +6.0 | -19.0 / -19.1 | -2.6 / -2.5 |
| 047 Muhammad | 11083998 | 39 | 604.2-1467.6 | -24.2 | +5.6 | -19.0 / -19.1 | -3.2 / -3.3 |
| 048 Al-Fath | 11083998 | 30 | 1465.3-2373.2 | -23.6 | +5.0 | -19.0 / -19.0 | -3.0 / -3.2 |

- 046 is the widest gain split in the set: ayahs 1-14 sit at the tail of part 34 and need +7.0 dB, ayahs 15-35 open part 35 and need +6.0 dB. Cutting one gain for both would have put a 1.0 dB step at 46:15. Both regions land at -19.0 with 6 dB of peak headroom. 045 is the other extreme: its own slice of part 34 reads -26.2 LUFS even though 046's slice of the same part reads -25.5, so the part figure tells you nothing about the slice.
- 044 is 64k peak-bound: the 64k encode decodes at -1.1 dBTP and cannot take the extra 0.4 dB that would bring it to -19.0, so it ships at -19.4. Do not raise it.
- Every part here opens on the surah the map says, except that part 35 opens with the basmala and then 46:15 at 9.7 s; 046 ayah 1 ("حم") is 5 s and sits at the very end of part 34. Part 34 does not open on 045: the end of 044 (044046 onward) is the tail of part 33, and 045 starts 1804.9 s into part 34.
- The gain column for 042-045 is derived, not read from the run log: gain = measured after-level - master span LUFS + 0.4 dB encoder cost. The formula reproduces the two runs where the applied gain is known exactly (047 +5.6, 048 +5.0), so it is stated here rather than guessed. 046's two gains were measured and applied directly.
- Word check before push, every surah: the last ayah ends on its final word in all seven. 046001 is "حم" and returns no transcript words; verified by RMS (-30.2 dBFS) and 5.13 s duration instead.
- Live totals vs master spans: 042 1342.3 / 1342.3, 043 1263.9 / 1263.9, 044 542.8 / 542.8, 045 734.0 / 734.0, 046 912.6 / 912.5, 047 863.4 / 863.4, 048 907.8 / 907.8. The surah total follows the master, so it differs from any earlier live build that was levelled per ayah.
- 041 is not in this set: it was dropped from this lane and handed to the 039-040 lane, which already had part 32 open.

## 020 Ta-Ha (2026-12-04)
- straddles two parts: files 000-036 from part 11083973, 037-135 from part 11083991
- 020037 does not sit in the first part at all: it begins at 8.97 s of part 11083991, immediately before 020038 at 15.49 s, because 020036 ends at 2403.5 s of a part that runs out at 2408.45. An unconstrained search had placed it at 2388.66 on a repeated phrase (0.636); pinned by neighbour, it correlates at 0.961
- two span gains, +0.40 dB (part 11083973) and +2.30 dB (part 11083991), both well inside the -1.0 peak ceiling: -19.0 LUFS at 128k, -19.4 at 64k, peak -2.3 / -2.9
- 020035 sat at a 1.60 s head, so it is cut with a 0.10 s offset to a 1.50 s head
- all 136 files word-checked, 0 flags; no head over 1.5 s, no tail over 2.0 s

## 066 At-Tahrim (2026-12-04)
- cut from part 39 (ref 11083997, 2804.69 s, -21.6 LUFS, peak -4.9); the whole surah sits inside that part
- basmala pinned at 232.63 s by correlation (0.995) against the stated 231.9 s, the difference being the file's own head silence
- one span gain +2.5 dB -> -19.0 LUFS at 128k, -19.4 at 64k, peak -3.4 / -3.5. Not peak-bound
- 13 files; no head over 1.5 s, no tail over 2.0 s; all 13 word-checked, 0 flags
- tail check on the last speech run of 066012 reads "وكتبه وكانت من القانتين", the surah's own last words, so no trailing basmala

## 015 Al-Hijr (re-cut 2026-12-04)
- cut from radio part 19 (ref 11083988), span 0-954.30 s of the part, first generation, never re-encoded from an existing file
- 100 files (basmala + 99 ayat); one span gain +3.2 dB; -19.0 LUFS, TP -4.4 dBFS
- boundaries on the pause nearest each next ayah's first word; the last file ends on the surah's final word
- word check 100/100 files, 4 flags: 015001 carries a basmala artifact before the huruf muqatta'a, 015049 and 015092 are tokenisation, 015016's last word is misheard while its tail measures -52 dB RMS and its duration is inside the live file's - tested and shipped
- total 954.3 s against the live 949.55 s; the extra 4.75 s is the master span, not padding

## 016 An-Nahl (re-cut 2026-12-04)
- straddles two parts: basmala + ayat 1-80 from part 19 (span 954.30-2744.23 s), ayat 81-128 from part 1 (ref 11546051, span 0.00-933.54 s)
- 129 files (basmala + 128 ayat); two span gains, -1.0 dB on the part 19 half and -0.7 dB on the part 1 half; -19.0 LUFS on both halves, TP -6.2 (ayat 1-80) and -3.5 (ayat 81-128)
- the basmala file 016000 measures -22.7 LUFS on its own because the sheikh's basmala is soft in the master; the same span gain was applied and the level was not raised
- SEAM at 016:81: speech-only measurement over 60 s either side with silence under -35 dB stripped gives part 19 -16.4 LUFS against part 1 -21.0 LUFS, a 4.6 LU step. The step is in the master, not a gain error, and it is accepted with no ramp: a ramp inside a surah would edit the sheikh's performance
- 016068: the first alignment collapsed this ayah to 0.3 s and pushed its audio into 016069. Recomputed from the word timestamps to the pause after يعرشون at 2334.09 s. Caught by file duration, not by the word gate
- part 1 opens with an isti'adha and basmala artifact and then goes straight to 016:81; ayat 70-80 are not in part 1, which is what proves the split point
- word check 129/129 files, 17 flags, all of them ASR truncation, repetition loops or tokenisation; every file that follows a flagged one starts on the correct ayah head, so no cut overran its ayah

## 009 At-Tawbah, 010 Yunus, 101 Al-Qari'ah, 113 Al-Falaq level pass (2026-12-05)
- 009: live was -22.0 LUFS TP -3.9. Gain +2.9 dB, peak-bound: lands -19.6 LUFS, TP -1.2. More gain would cross the -1.0 dBTP ceiling; not chased, no limiter.
- 010: live was -19.0 LUFS but clipping, TP +0.6 (27 files over -1.0). Peak cap -1.5 dB -> -20.9 LUFS, TP -1.3. Ceiling wins over target.
- 101: live -18.3 LUFS. Gain -0.2 dB -> -19.0 LUFS, TP -1.7.
- 113: live -18.3 LUFS. Gain -0.2 dB -> -19.0 LUFS, TP -1.7.
- All four: gain on the existing cut, boundaries untouched.

## 004 An-Nisa level pass (2026-12-05)
- live was -19.7 LUFS, TP -1.7. Gain +0.6 dB -> -19.5 LUFS, TP -1.5, inside the -1.0 dBTP ceiling. Gain on the existing cut, boundaries untouched.

## 063 Al-Munafiqun (closed 2026-12-05)
- limiter-free re-cut from radio part 38 (refno 11084002), span 2032.06-2322.93, one span gain +2.0 dB, no limiter -> -20.3 LUFS (128k) / -20.3 (64k), worst-file TP -1.2 / -1.3
- 12 files (basmala + 11 ayat); boundaries re-derived by waveform cross-correlation against the part and snapped to pause midpoints with 120 ms edge fades
- PEAK-BOUND: ships 1.3 LU short of -19.0 because 063001 tops out at the -1.0 dBTP ceiling
- the previous build's 063011 carried the full sadaqa Allah al-adhim tail (17.79 s); the re-cut ends on ta'malun at 2322.93 with a 0.2 s fade, sadaqa excluded
- note: the old 063 files were NOT cut from this part-38 master (waveform uncorrelated, r=0.07, while 061/062/064 match at r~1.0); the re-cut restores source consistency with the neighbours

## 062 Al-Jumu'ah (cleanup pass closed 2026-12-05)
- stale: the shipped 062011 already includes the full madd of al-raziqin (fades by 2029.5 s in the part) and correctly excludes the sadaqa (2029.6-2030.2). No work needed.

## Surahs 007-010, radio re-cut (2026-12-05)
- Source: misrquran radio master, parts 11-15. The previous build cut at the middle of each pause but dropped the pause's tail and head, so every join lost about 1.5 s of the sheikh's own silence. The re-cut splits each pause across the two files that meet there - tail of one, head of the next - and the midpoint is not required.
- Method: 8 kHz / 10 ms envelope, speech-unit segmentation at a 0.8 s gap, DP fit of unit spans to ayah text length, cut at the quietest frame inside each pause. Re-encoded from the master, so no frame was ever moved.

| surah | parts | files | joins | total before -> after (s) | 128k LUFS / TP | 64k LUFS / TP |
| --- | --- | --- | --- | --- | --- | --- |
| 007 Al-A'raf | 11,12,13 | 207 | 206 | 4460.07 -> 4789.38 (+329.3) | -19.0 / -1.1 | -19.4 / -1.3 |
| 008 Al-Anfal | 13 | 76 | 75 | 1763.89 -> 1870.68 (+106.8) | -19.0 / -1.6 | -19.0 / -1.2 |
| 009 At-Tawbah | 13,14 | 129 | 128 | 3157.73 -> 3333.99 (+176.3) | -19.1 / -1.1 | -19.5 / -1.3 |
| 010 Yunus | 14,15 | 110 | 109 | 2256.57 -> 2413.28 (+156.7) | -19.9 / -1.0 | -20.6 / -1.3 |

- 010 is peak-bound: at -19.0 its decoded peak crosses the -1.0 dBTP ceiling, so it ships 0.9 LU low at 128k and 1.6 LU low at 64k. The ceiling wins over the target; do not raise it.
- Every join in the four sits inside a measured silence, the loudest cut point at -47 dB or lower. Each new file was checked against the old build for content continuity: the old speech inside the new files correlates at 0.98 or better, so nothing was cut off.
- Part-13 gate before any of this shipped: the same method reproduced 008's 75 known ayah starts with a median error of -0.02 s, 74 of 75 within 1 s. The single miss is ayah 1 absorbing the basmala, which is why the basmala now always gets its own unit.

## The twelve from mp3quran r1, re-cut from the radio (2026-12-05)
- Source change: these twelve were previously cut from the mp3quran r1 per-ayah set. They are now cut from the misrquran radio master, so every re-cut surah in both repos comes from one performance. Head-template correlation between the r1 files and the radio is 0.086 for this set - a different session, different tempo - so nothing was reused: every file is a fresh encode from the master.
- Basmala: in this recording the basmala is its own phrase before ayah 1, so it ships as 000. Where a part opens mid-mushaf the part head may carry an isti'adha; it is not part of the surah and is dropped.

| surah | part(s) | files | span in the part(s) (s) | 128k LUFS / TP | 64k LUFS / TP |
| --- | --- | --- | --- | --- | --- |
| 029 Al-Ankabut | 27 | 70 | 852.43-2269.71 (1417.28) | -19.5 / -1.8 | -19.9 / -1.2 |
| 030 Ar-Rum | 27 + 28 | 61 | 2270.39-2391.89 and 0.30-977.55 (1099.14) | -19.5 / -1.7 | -20.4 / -2.5 |
| 032 As-Sajdah | 28 | 31 | 1679.23-2183.94 (504.71) | -19.5 / -1.0 | -20.3 / -1.7 |
| 059 Al-Hashr | 38 | 25 | 124.15-844.20 (720.05) | -19.4 / -5.3 | -20.2 / -5.9 |
| 081 At-Takwir | 40 | 30 | 2095.05-2246.76 (151.71) | -19.5 / -2.6 | -19.9 / -3.2 |
| 084 Al-Inshiqaq | 41 | 26 | 4.70-156.31 (151.61) | -19.5 / -3.6 | -19.9 / -4.4 |
| 085 Al-Buruj | 41 | 23 | 156.90-316.45 (159.55) | -19.4 / -3.8 | -19.8 / -3.8 |
| 086 At-Tariq | 41 | 18 | 317.30-419.19 (101.89) | -19.5 / -5.1 | -20.0 / -5.5 |
| 087 Al-A'la | 41 | 20 | 420.30-534.44 (114.14) | -19.5 / -4.1 | -20.0 / -5.2 |
| 088 Al-Ghashiyah | 41 | 27 | 535.20-680.38 (145.18) | -19.4 / -4.5 | -19.8 / -3.7 |

- 029 is the only file of the twelve that needed a limiter: its peaks ran 2 dB hot against -19.0, so it takes a true-peak limiter at -1.5 dB and lands at -19.5. The other eleven are limiter-free.
- 030 straddles parts 27 and 28. The join sits in the pause between 30:8 and 30:9, and the ayah count is continuous across it with no repeat and no gap.
- 084 opens part 41. The part head is an isti'adha at 0.22-4.70 s which is dropped, then the basmala at 4.70-9.84, then ayah 1.
- 083's last ayah is followed by صدق الله العظيم in part 40; the sadaqa is excluded, as in 063.
- Boundary shape: every file's head silence is 1.4 s or less and every tail 1.3 s or less, so each pause is split between the two files that meet there rather than piled on one side. Two files in 059 were over the 1.5 s head ceiling and their cuts were moved 0.29 s and 0.15 s further into the same pause before shipping.
- Fit quality, stated honestly: the duration-against-text check sits between 0.76 and 1.49 of expectation for the shipped files. The two surahs whose fit was weakest against the text prior (082 at 0.70, 083 at 0.75) are exactly the two the transcript check failed, and they are NOT in this push - see below.
- First-pass error, fixed before shipping: the fit put the basmala one unit late in 081, so 082's real basmala sat on the tail of 081's last ayah. The transcript check found it; 081_029 is now 11.91 s and ends on ayah 29, and 082's basmala is its own file in the 082 re-fit.
- 082 and 083 are held back: they still ship their old mp3quran r1 files in this commit. The transcript check found real boundary errors inside both - 082_012 carries ayah 12 and 13, 082_019 carries only the second clause of ayah 19, and in 083 the 26/27 cut sits 3.1 s early with a one-ayah shift running from 027 to 036. They will ship in a second commit once the re-fit is transcribed.

## 64k rebuilds (2026-12-05)
- 002246 (Al-Baqarah 246) and 004136 (An-Nisa 136): the shipped 64k files did not match their 128k twins in length or content. Both rebuilt from the radio master at 64k on the same cut points as the twin, levelled to the twin. Now 56.095 s and 33.153 s, identical to the 128k files to the millisecond.
- 007195 was reported broken but is not: both editions are 43.35 s and match the 128k twin. Nothing changed.

## 082 Al-Infitar and 083 Al-Mutaffifin, re-cut from the radio (2026-12-05)
- Both come from radio part 40, same method as the ten in the commit before this one, but both needed a second pass after the transcript check. Neither was pushed until the corrected build was transcribed.
- 082: the first fit put ayah 13 at the tail of 082_012 and split ayah 19 between 018 and 019. Fixed: 082_012 is ayah 12 (4.04 s) and 082_013 is ayah 13 (5.66 s), split at the real pause at 2319.96 in the master (0.0003 RMS); ayah 19 is one file of 11.84 s. 20 files, 118.38 s, -19.5 LUFS (128k) / -19.9 (64k), TP -3.9 / -4.5.
- 083: the reciter pauses inside ayah 26, between ختامه مسك and وفي ذلك فليتنافس المتنافسون, and the first fit took that pause as an ayah boundary - so ayah 26 was split across two files, the run 027 to 033 was one ayah behind, and 034 packed ayahs 33 and 34. Fixed: 083_026 is one span cut from the master, 2529.95-2540.07 (10.12 s), holding both clauses of ayah 26 with the reciter's own 1.3 s pause inside it; old 028-033 keep their audio and become 027-032; old 034 splits at the real pause at 2592.89 into 033 (6.33 s, ayah 33) and 034 (7.29 s, ayah 34); 035 and 036 unchanged. 37 files, 248.07 s, -19.5 / -19.9, TP -2.0 / -2.3.
- 082_000 and 083_000 are the basmala, as in the other ten. 083's صدق الله العظيم after ayah 36 is excluded.
- Verification: the transcript lane read every file of 082 and every file of 083 in the corrected build and matched each to its ayah against the Uthmani text. Every file's head silence is 1.4 s or less and every tail 1.3 s or less, and each file's duration reproduces its planned span to the millisecond.
