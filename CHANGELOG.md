# Changelog

## 2.0.0 — December 2026

### Added
- Table `onomastics` — migrated from the standalone `onomastics.brodsky` database. Contains 2,958 proper name occurrences across 521 Brodsky poems. Each row links a proper name to a specific poem (`id_verse` FK → `poems`) and line (`row_key`).
  - `wordform` — the proper name (canonical form)
  - `wordtype` — semantic category (31 types: топоним, персонаж библейский, историко-культурный деятель, etc.)
  - `descript` — further description (century, city, field of activity)
  - `itisname` — 1 if the name appears in the poem title
  - `itisepig` — 1 if in epigraph
  - `itisdedc` — 1 if in dedication
  - `id_wordacc` — FK → `wordacc_reference`
- Table `wordacc_reference` — lookup table for cultural/geographic/religious attribution of proper names (70 entries). Normalized from the former `wordacc` varchar field.
- New files `wordacc_reference.sql` and `onomastics.sql` (import in this order, after the existing tables).

## 1.0.0 — April 2026

- Initial release: metric, strophic, rhyme and grammatical analysis (~98,000 lines).
