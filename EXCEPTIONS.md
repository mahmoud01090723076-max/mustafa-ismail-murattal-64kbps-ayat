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
