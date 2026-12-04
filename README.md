# Word counts of classic public-domain books

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24841836.svg)](https://doi.org/10.5281/zenodo.24841836)

Exact word counts for 143 classic books, counted from the Project Gutenberg plain-text file of each one, with reading times at 250 words per minute.

Each book also has its own page with reading times at other speeds and a daily plan: https://www.readkinetic.com/how-long-to-read/books

## Files

- `classic-book-word-counts.csv`: one row per book. Columns: slug, title, author, words, hours_at_250_wpm, gutenberg_id, source_url, page_url.
- `classic-book-word-counts.json`: the same records, plus the method, the licence, and a note on each book where something was left out of the count.

## How the words were counted

Counted from the Project Gutenberg plain-text file of each book. Removed before counting: the Project Gutenberg licence header and footer, and, wherever they came to more than about 1% of the book, introductions, notes and indexes added by a later editor or translator (each book's note says what was removed). Kept: the author's own prefaces and the edition's contents list. A word is a whitespace-separated run that contains a letter or a digit.

Counted on 2026-12-04. The live, updated copy is always at https://www.readkinetic.com/data/classic-book-word-counts.csv

## Licence

CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). You can use, share and adapt the data for any purpose, including commercially, as long as you credit ReadKinetic with a link to https://www.readkinetic.com/how-long-to-read/books

## Cite

Turan, E. (2026). Word counts of classic public-domain books [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24841836
