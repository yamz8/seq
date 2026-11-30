# Review of Seq

Findings from reading the parser, the tools, the window, and the catalogs, then
running `build/seqview` on cases the tests do not cover. Ordered by how much
they change a result or lose work. Each one cites the code that causes it.

## Results that are wrong

### GC% drops IUPAC S and W

S is always G or C, and W is always A or T. The counter only accepts literal
G, C, A, T, and U, so S and W are in neither total.

```cpp
// src/fastx.cpp
if (upper == 'G' || upper == 'C')
    gc += quint32(counts[c]);
if (upper == 'A' || upper == 'T' || upper == 'U')
    at += quint32(counts[c]);
```

`gcPercent` returns 0 when both totals are empty, so a consensus of S is
reported as 0% GC rather than 100%, or as unknown.

```
$ printf '>consensus\nSSSSSSSSSS\n' > s.fa
$ seqview stats s.fa --json
gc_percent 0

$ printf '>mix\nSSSSAAAA\n' > m.fa
$ seqview stats m.fa --json
gc_percent 0          # S is G or C, so this is 50%
```

A file of `SSSSSSSS`, `SSSSAAAA`, and `GGGGAAAA` reports 33.33% instead of
66.67%. `tests/formats.py` uses the same formula, so the suite cannot catch
it. R and Y are a judgement call. S and W are not.

### Reverse complement, copy, and export disagree

Ctrl+C writes the strand on screen and reverses the quality. Export of the
selected record writes `m_record`, which is always the file orientation.
`toggleReverse` never touches `m_qualities`, so after R the quality chart's
position 1 is the right-hand end of the sequence on screen.

### Both-strand search hides the strand

The checkbox defaults to on, and a hit is only an accent highlight. A reverse
hit is the complement of the motif, with no `+` or `−` anywhere in the window.
`seqview grep` reports the strand. The window does not. The match counter is
a count of hits, not records, and nothing says which is which.

### The ORF list stops at 2000 without saying so

`orfCount` is the full count. The list is `qMin(size, MaxOrfs)` with
`MaxOrfs` of 2000, and nothing says the rest were dropped. A chromosome at
the spin box's minimum of 30 bp will hit that.

The finder also keeps only the first ATG before each stop. `ATGATGAAATAG`
translates to `MMK*`, and the inner `MK*` is never listed. It ignores GTG and
TTG starts, and ORFs that run off the end of a contig. That is a poor fit for
the chromosome case the README advertises. The header documents the first-ATG
rule, so this is a limitation rather than an accident, but the silent cap is
a bug.

## Data and the GUI thread

### Chart SVG export is not atomic

The comment says a failed export never leaves half a file. The code deletes
the destination, then renames a temp file over it. If the rename fails, the
temp is still set to auto-remove, so both the old file and the new chart are
gone. A crash between the two calls loses the file the user chose to replace.
It then forces mode `0644`, ignoring the umask and the replaced file's
permissions.

```cpp
// src/chart.cpp
QFile::remove(path);
if (!QFile::rename(temporary.fileName(), path)) {
    *error = problem(Problem::CouldNotSaveFile, {path});
    return false;
}
temporary.setAutoRemove(false);
QFile::setPermissions(path, QFile::ReadOwner | QFile::WriteOwner | QFile::ReadGroup | QFile::ReadOther);
```

FASTA and FASTQ export correctly uses `QSaveFile`. The chart path should too.

### A gzipped file can index with a short cache

The uncompressed copy is written with `fwrite`, and the return value is
ignored. The index still comes from the original stream, so the record list
looks complete. Later random reads, and motif search, use the cache. Search
also never reads `parser.error()`, so a short or corrupt cache becomes a
successful partial match list. `seqview grep` does check the parser error.
The window does not.

There is no check that the cache grew to the uncompressed size, and no check
that the record read back has the ID the index stored. A wrong offset shows
the index's ID over some other record's sequence.

### Switching files blocks the GUI, and a chromosome cannot be cancelled

`cancelWork()` calls `waitForFinished()` on the GUI thread, and it sets the
cancel flag only after the record, translation, and ORF workers have already
been waited out. Those workers do not look at the flag. Cancel is also only
checked between records. A chromosome is one record, so indexing it cannot be
interrupted, and the progress bar stays indeterminate (`progress <= 0`) for
the whole parse. That is the case the progress bar was meant to cover.

R, Ctrl+C, and export of the selected record then reverse-complement or
serialize that chromosome on the GUI thread. Translation and ORF search were
moved off it. These were not. Closing the window also drops an in-progress
export: background jobs do not hold a `QEventLoopLocker`, so the event loop
exits under them. `QSaveFile` keeps the target intact, but the export is
lost without a notice.

### Exporting a record that is still loading fails silently

`exportTo` returns false when `m_recordLoading` is set. The file dialog has
already closed, and neither `error` nor `notice` is set. Ctrl+C does the same
quiet return.

## The window lies about the search

The motif box, the ID/Motif combo, and Both strands are inputs for the next
Enter. They do not change the active filter. Export of "Matching records"
writes `m_records.filter()`, which is the previous search. Uncheck Both
strands, or switch to ID, and export without pressing Enter, and the file is
the old hit set.

Escape does not match the help text. While the field is focused, Escape only
blurs, and it only clears the search if the field is already empty. The
second Escape clears the filter but leaves the query in the box. The clear
button clears both.

Opening a protein file does not reset `detailTab`. Translation and ORFs hide,
but the stack stays on that index, so the pane is the empty nucleotide tab.
The search field also keeps the previous file's query after the backend has
cleared the search.

At the window's own minimum width (760), the record list takes 320 px and a
60-column line is 509 px (monospace at 13 px, measured). The sequence list
clips and has no horizontal scrollbar, so the last third of every line is
unreachable. Wrapping at 80 columns is worse. `qmllint` also flags the
divider in `Main.qml`: `width: 1` on a layout item is undefined. Use
`implicitWidth`.

PgUp and PgDn scroll the sequence even when the summary is showing, so they
appear to do nothing there.

## It does not follow the desktop

The running theme is Tokyo Night (`background = #1a1b26`,
`foreground = #a9b1d6`, accent `#7aa2f7`). Seq only reads the accent. The
window is hardcoded `#0e0e10` / `#e6e6ea`, `Material.theme` is always Dark,
and chart text, grids, banners, and base colors are fixed hex. Catppuccin
Latte is `#eff1f5` on `#4c4f69`. Seq stays a dark window either way.
`accentForeground` exists and is used on one button.

Rounding is polled from `hyprctl` every second, including while the window is
inactive, instead of Hyprland's `configreloaded` socket. `Material.roundedScale`
is set on the window, where it is not inherited, and not on the tool buttons,
tabs, checkbox, or summary buttons. Text sizes are fixed pixel sizes, so the
desktop text size does nothing.

Help and Export are siblings of the mirrored root, not children, and neither
sets mirroring on its content. In Arabic they stay left to right. The
selection bar in the record list is placed at `x: 0`, which mirroring does
not flip.

## Language, the command line, and the tests

`en.json` has 3 plural keys. The other catalogs have about 108.
`shippedCatalogsAreValid` only checks that the JSON parses, so a new `qsTr()`
is invisible to CI. These source strings are in no catalog, so they can never
be reordered: `GC %1%`, `%1 kDa`, `GC`, `GC %`, `ID`, `Q`, `aa`, `bp`,
`kDa`. Units can stay as they are. The format strings should not.

Polish, Russian, and Ukrainian plurals have no `other` form. Integer counts
happen to avoid it. The translator's fallback is `other`, so any count that
misses a category comes back in English.

Open failures are translated twice, badly. The indexer returns an English
`problem()` string. The window wraps it in `tr("Could not open %1: %2")` and
then runs `translatedProblem` on the result. In Danish the wrapper translates
and the reason stays English, because the English template no longer matches.
A stored error or notice is also not rebuilt when the language changes.

`seqview grep --max 1 --json` exits 0, writes nothing to stderr, and sets
`"truncated": true` only inside the JSON. A caller that checks the status
code treats a partial hit list as complete.

```
$ seqview grep eco.fa GAATTC --max 1 --json
exit=0
stderr=0 bytes
{"truncated": true, "count": 1, ...}
```

`filter --min-q` on FASTA also exits 0 after writing 0 records, with no note
that those records have no qualities. Negative `--min-len` is silently
ignored. `--bins abc` becomes 1 bin.

The tests never load `Main.qml`, so none of the window bugs above can fail
CI. There is no check that `en.json` lists every translated string.

## Limits worth knowing

- A record longer than 4 GiB truncates `IndexEntry::length` (`quint32`) and
  the GC and AT counts. The sequence itself is still a `QByteArray`. Gzipping
  one write larger than 4 GiB truncates too: `deflateOut` stores the size in
  zlib's `uInt`. Streaming export chunks at 1 MiB, so only a single selected
  record hits this.
- IDs longer than 65535 bytes are cut in the index. The detail header uses
  that cut ID. Copy and export use the full ID from the record.
- Mean quality is stored as `float`, then multiplied back by length for the
  file mean. Long reads lose a fraction of a point.
- Old Illumina FASTQ (Phred+64) is read as Phred+33, so every score is 31
  points too high and the coloring all looks fine.
- The open dialog always starts in the home directory, not the last folder
  or the open file's folder.
- The desktop file does not claim gzipped FASTA or FASTQ, so a file manager
  will not offer Seq for `reads.fq.gz`.
- `pkgbuild/PKGBUILD` has an empty `source` and builds the working tree. It
  is enough for `bin/install`, and it is not a recipe that can be published.

## Suggested order

1. Count S as GC and W as AT, and show nothing rather than 0% when no base
   was countable.
2. Make export, copy, and the quality chart all use the strand on screen.
   Show `+` or `−` on motif hits.
3. Write chart SVG through `QSaveFile`. Check the cache `fwrite`, and fail
   the index if the copy is short. Surface search parse errors.
4. Stop calling `waitForFinished()` on the GUI thread. Cancel inside a long
   record, and keep a `QEventLoopLocker` so an export finishes after the
   window closes.
5. Apply Both strands and the search mode when they change, or do not offer
   export of matching records until the box and the filter agree.
6. Follow the whole Omarchy palette, light and dark, and the text size. Set
   `Material.roundedScale` on each control. Mirror the popups.
7. Make `en.json` the full string list and fail CI when a catalog drifts.
   Reset the detail tab for protein files. Give the sequence view a
   horizontal scroll. Exit non-zero, or say so on stderr, when grep stops
   early or a quality filter matches nothing because the file is FASTA.
