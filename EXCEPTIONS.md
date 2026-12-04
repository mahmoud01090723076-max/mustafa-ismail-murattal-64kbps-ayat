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
