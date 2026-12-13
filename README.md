# Russian Poetry Corpus Dataset

A structured dataset of metric, strophic, rhyme, and grammatical analysis of Russian poetry.

## Description

The dataset contains numerical representations of poetic meter, strophic structure, rhyme patterns, and grammatical analysis for selected Russian poets.

The key distinction from [The Russian National Corpus](https://ruscorpora.ru/en) is the **numerical representation of verse metrics** (e.g., `01010101` instead of "четырёхстопный ямб" / "iambic tetrameter"), enabling computational and statistical analysis.

Since version 2.0.0 the dataset also includes an **onomastic layer** for Joseph Brodsky's poems: proper names (toponyms, biblical and historical figures, etc.) linked to the exact poem and line, with a cultural/geographic/religious attribution.

### What's new in 2.0.0

- Table `onomastics` — migrated from the standalone `onomastics.brodsky` database. Contains 2,958 proper name occurrences across 521 Brodsky poems. Each row links a proper name to a specific poem (`id_verse` FK → `poems`) and line (`row_key`).
  - `wordform` — the proper name (canonical form)
  - `wordtype` — semantic category (31 types: топоним, персонаж библейский, историко-культурный деятель, etc.)
  - `descript` — further description (century, city, field of activity)
  - `itisname` — 1 if the name appears in the poem title
  - `itisepig` — 1 if in epigraph
  - `itisdedc` — 1 if in dedication
  - `id_wordacc` — FK → `wordacc_reference`
- Table `wordacc_reference` — lookup table for cultural/geographic/religious attribution of proper names (70 entries). Normalized from the former `wordacc` varchar field.

### Known Limitations

Corpora are not fully complete for each poet — estimated coverage is 90% or above. This level of completeness is sufficient for corpus-level analysis.

Syntax analysis is in progress: sentence segmentation of poems is complete (`poem_sentences`), but clause-level parsing (`sub_sentences`, `extracted_ranges`, `coordinate_segments`) is still being developed.

## Statistics

- ~98,000 analyzed poetry lines
- 2,958 proper name occurrences (onomastics) across 521 Brodsky poems

## Poets

| Poet | Original Name |
|------|---------------|
| Brodsky, Joseph | Бродский, Иосиф |
| Dashevsky, Grigory | Дашевский, Григорий |
| Gumilev, Nikolai | Гумилёв, Николай |
| Horace (in Russian translations) | Гораций |
| Khodasevich, Vladislav | Ходасевич, Владислав |
| Mandelstam, Osip | Мандельштам, Осип |
| Nabokov, Vladimir | Набоков, Владимир |
| Rein, Yevgeny | Рейн, Евгений |

## Data Sample

Example rows from `metrical_lines`:

| id_metrical_line | id_verse | row_key | line | representation | meter_group | number_of_tonic_feet | representation_with_spaces | irregularity_on_syllable | length | ending |
|---|---|---|------|----------------|-------------|---|----------------------------|---|---|---|
| 37903 | 3930 | 1 | Ни страны, ни погоста | 0010010 | Анапест | 2 | 0 01 0 010 | 0 | 7 | 10 |
| 37904 | 3930 | 2 | не хочу выбирать. | 001001 | Анапест | 2 | 0 01 001 | 0 | 6 | 1 |
| 37905 | 3930 | 3 | На Васильевский остров | 0010010 | Анапест | 2 | 0 0100 10 | 0 | 7 | 10 |
| 37906 | 3930 | 4 | я приду умирать. | 001001 | Анапест | 2 | 0 01 001 | 0 | 6 | 1 |

> **Note:** In `representation`, `0` = unstressed syllable, `1` = stressed syllable. `representation_with_spaces` shows the same pattern split by words. This numerical encoding enables computational analysis of meter patterns across the entire corpus.

## Download

### GitHub Releases
[Latest version](../../releases/latest) - `russian-poetry-corpus-dataset` (~ 10MB)

### Zenodo (Permanent Archive)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19435426.svg)](https://doi.org/10.5281/zenodo.19435426)

The badge above is the concept DOI and always resolves to the latest version. Version 2.0.0: [10.5281/zenodo.25162081](https://doi.org/10.5281/zenodo.25162081).

The Zenodo archive provides a permanent, citable version with guaranteed long-term preservation backed by CERN.

## Database Schema

See the [PoetryCorpusModel](https://github.com/MyropolskyiHennadii/PoetryCorpusModel) repository for the full entity-relationship model (Java/JPA).

### Entities

| Entity | Table | Description |
|--------|-------|-------------|
| Author | `authors` | Poet/author information |
| BooksSource | `books_source` | Book or publication source |
| Poem | `poems` | Individual poem |
| MetricalLine | `metrical_lines` | Single metrical line of a poem |
| GrammaticalLine | `grammatical_lines` | Grammatical analysis of a metrical line |
| Rhyme | `rhymes` | Rhyme characteristics of a metrical line |
| Strophe | `strophes` | Strophe characteristics of a metrical line |
| MetersGroup | `meters_group` | Meter type definitions |
| PoemSentence | `poem_sentences` | Sentence extracted from a poem |
| SubSentence | `sub_sentences` | Sub-sentence (clause) within a poem sentence |
| CoordinateSegment | `coordinate_segments` | Coordinate segment within a sub-sentence |
| ExtractedRange | `extracted_ranges` | Character range extracted from a sub-sentence |
| Onomastic | `onomastics` | Proper name occurrence in a poem (Brodsky, 2,958 rows) |
| WordaccReference | `wordacc_reference` | Cultural/geographic/religious attribution of proper names (70 entries) |

### Key Columns (`metrical_lines`)

| Column | Type | Description |
|--------|------|-------------|
| `id_metrical_line` | INT | Primary key |
| `id_verse` | INT | FK → `poems` |
| `row_key` | INT | Line position within the poem |
| `line` | VARCHAR | Original text of the line |
| `representation` | VARCHAR | Numerical stress pattern (e.g., `0010010`) |
| `meter_group` | VARCHAR | Meter type name (e.g., Анапест) |
| `number_of_tonic_feet` | INT | Number of metrical feet |
| `representation_with_spaces` | VARCHAR | Stress pattern split by words (e.g., `0 01 0 010`) |
| `irregularity_on_syllable` | INT | Syllable position of metrical irregularity (0 = none) |
| `length` | INT | Total number of syllables in the line |
| `ending` | VARCHAR | Clausula type: `1` = masculine, `10` = feminine, `100` = dactylic, etc. (pattern mirrors the ending stress) |

### Entity Relationships

```
Author (1) ──────────< (N) BooksSource (1) ──< (N) Poem
                              │                   │
                              ├──< (N) Poem...    ├──< (N) MetricalLine
                              │                   │         ├──── (1) GrammaticalLine
                              │                   │         ├──── (1) Rhyme
                              │                   │         └──── (1) Strophe
                              │                   │
                              │                   ├──< (N) Onomastic >──(N:1)── WordaccReference
                              │                   │       (FK: id_verse, id_wordacc;
                              │                   │        logical link to MetricalLine
                              │                   │        via id_verse + row_key, no FK)
                              │                   │
                              └──< (N) PoemSentence
                                          │
                  ┌───────────────────────────────────────────┐
                  │           SubSentence                     │
                  │  FK: id_book_source   → BooksSource       │
                  │  FK: id_verse         → Poem              │
                  │  FK: id_poem_sentence → PoemSentence      │
                  │                                           │
                  │  ├──< (N) CoordinateSegment               │
                  │  └──< (N) ExtractedRange                  │
                  └───────────────────────────────────────────┘

MetersGroup (standalone, no FK relations)
```

#### Onomastic ↔ line of a poem

`onomastics` has no foreign key to `metrical_lines`. The line is found by a logical join on the poem and the line position:

```sql
SELECT o.wordform, o.wordtype, w.wordacc, ml.line
FROM onomastics o
JOIN metrical_lines ml ON ml.id_verse = o.id_verse AND ml.row_key = o.row_key
LEFT JOIN wordacc_reference w ON w.id_wordacc = o.id_wordacc;
```

Note: when `itisname = 1`, `row_key` is often 1, meaning the title, not the first line of the poem body. To analyse names only within the poetic text, filter on `itisname = 0 AND itisepig = 0 AND itisdedc = 0`.

### Relationship Details

| Parent | Child | Type | FK Column |
|--------|-------|------|-----------|
| Author | BooksSource | One-to-Many | `id_author` |
| BooksSource | Poem | One-to-Many | `id_book_source` |
| BooksSource | SubSentence | One-to-Many | `id_book_source` |
| Poem | MetricalLine | One-to-Many | `id_verse` |
| Poem | SubSentence | One-to-Many | `id_verse` |
| MetricalLine | GrammaticalLine | One-to-One | `id_metrical_line` |
| MetricalLine | Rhyme | One-to-One | `id_metrical_line` |
| MetricalLine | Strophe | One-to-One | `id_metrical_line` |
| PoemSentence | SubSentence | One-to-Many | `id_poem_sentence` |
| BooksSource | PoemSentence | One-to-Many | `id_book_source` |
| Poem | PoemSentence | One-to-Many | `id_verse` |
| SubSentence | CoordinateSegment | One-to-Many | `id_sub_sentence` |
| SubSentence | ExtractedRange | One-to-Many | `id_sub_sentence` |
| Poem | Onomastic | One-to-Many | `id_verse` |
| WordaccReference | Onomastic | One-to-Many | `id_wordacc` |

## Installation

### Requirements
- MySQL 5.7+ or MariaDB 10.3+
- Approximately 100 MB disk space

### SQL Files

The release archive contains the following SQL files (import in this order due to FK dependencies):

1. `authors.sql`
2. `books_source.sql`
3. `meters_group.sql`
4. `poems.sql`
5. `metrical_lines.sql`
6. `grammatical_lines.sql`
7. `rhymes.sql`
8. `strophes.sql`
9. `poem_sentences.sql`
10. `sub_sentences.sql`
11. `coordinate_segments.sql`
12. `extracted_ranges.sql`
13. `wordacc_reference.sql` (must precede `onomastics.sql`)
14. `onomastics.sql`

### Import Instructions

1. **Create database:**
   ```sql
   CREATE DATABASE russian_poetry_corpus;
   ```

2. **Extract the zip file:**
   ```bash
   unzip russian-poetry-corpus-dataset.zip
   ```

3. **Import SQL files:**
   ```bash
   mysql -u your_username -p russian_poetry_corpus < authors.sql
   mysql -u your_username -p russian_poetry_corpus < books_source.sql
   mysql -u your_username -p russian_poetry_corpus < meters_group.sql
   # ... import remaining tables in the order listed above,
   # ending with wordacc_reference.sql and then onomastics.sql ...
   ```

4. **Verify import:**
   ```sql
   USE russian_poetry_corpus;
   SELECT COUNT(*) FROM metrical_lines;
   -- Should return ~98,000
   SELECT COUNT(*) FROM onomastics;
   -- Should return 2958
   SELECT COUNT(*) FROM wordacc_reference;
   -- Should return 70
   ```

## Sources

- https://lib.ru/BRODSKIJ/brodsky_poetry.txt
- https://mandelstam.hse.ru/collected
- https://gumilev.ru/
- http://az.lib.ru/h/hodasewich_w_f/
- https://lib.ru/POEEAST/GORACIJ/hor1_1.txt
- https://magazines.gorky.media/
- Other open sources

## License

This dataset is licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

You are free to:

✅ Use for any purpose (including commercial)

✅ Share and redistribute

✅ Modify and build upon

Under these terms:

⚠️ Attribution — Give appropriate credit

⚠️ ShareAlike — Derivatives must use the same license (keep it free)

Full license: https://creativecommons.org/licenses/by-sa/4.0/

## Related Projects

[Russian Poetry Corpus (apalladio.org)](https://apalladio.org/poetrycorpus/)

## Contributing

This database represents years of curation work. Contributions are welcome!
If you find errors or want to add new data:

1. Fork this repository
2. Make your changes
3. Submit a pull request with documentation

## Future Maintenance

This project is being made public to ensure long-term preservation of this data. If you're interested in maintaining or extending this database, please contact the original author.

## Contact

Original Author: Hennadii Myropolskyi
Email: miropolskij@gmail.com

For questions, suggestions, or collaboration opportunities.

## Citation

If you use this database in research or publications, please cite:

> Myropolskyi, H. (2026). Russian Poetry Corpus Dataset. GitHub.
> https://github.com/MyropolskyiHennadii/russian-poetry-corpus-dataset

---

Last Updated: December 2026
Database Version: 2.0.0
Total lines: 98,000+
