# Changes

## v1.2 (2026-12-14)

### Changed
- The inlined motif database is rebuilt from the 2026 collection: 1,232 -> 1,959 profiles. 1,510 are
  representatives reclustered from the 3,933 matrices of Supplementary Table S1 with a noise-aware column
  statistic (align, then per column z >= 4 and shift >= 0.25), taken as a greedy minimum dominating set of the
  graph of indistinguishable matrices, with ties resolved in favour of monomeric matrices, then human HGNC
  symbols, then information content; 449 are JASPAR CORE vertebrate profiles (JASPAR2026) that no
  representative matched and that are not within 0.8 gapped cosine of one. Names are
  `TF1[_TF2]_type_experiment_ID` and `MAxxxx.y_Name`. `motif_database.tsv` gives the original reference of
  every matrix and `MOTIF_REFERENCES.md` cites each collection once.
- Monomeric coverage rises from 212 to 408 entries, which is what the old database lacked: a monomer-sized
  query no longer has to match a CAP-SELEX dimer whose relevant half scores a fraction higher. On a K562 ATAC
  ETS motif the match is now `SPIB_monomeric` at 0.89 instead of the `SPIB_HOXC10` dimer at 0.33.
- One JASPAR profile (MA1930.2_CTCF) is left out because it is 33 columns wide and the scanner supports 1..32.

### Fixed
- Two undersized allocations wrote `width + 5` elements into `width * sizeof(T) + 5` bytes, which aborts on
  glibc (`malloc.c:2599 sysmalloc: assertion failed`) for every query on Linux. Both now allocate
  `sizeof(T) * (width + 5)`: `(*i).fraction[counter]` in the PWM allocator and `position_score` in the
  alignment. With this fix the program runs on Linux and agrees with motifscan's port of the same scoring
  (query ETS motif -> `ETV1_monomeric_HT-SELEX_ID-3302`, score 0.948319 from both).
