# The first 600 words of a novel are harder than the other 100,000

Flesch Reading Ease and Flesch-Kincaid grade level for 24 public-domain novels, scored twice: once on the opening ~600 words, once on the whole book.

**In 21 of 24 novels the opening is harder to read than the book it opens.** Average gap: **+12.9 points** of Flesch Reading Ease (about four school grades).

## The extremes

| Novel | Opening | Whole book | Gap |
|---|---|---|---|
| Tess of the d'Urbervilles | 22.0 | 64.8 | **+42.8** |
| Wuthering Heights | 38.9 | 67.0 | +28.1 |
| Pride and Prejudice | 32.8 | 59.5 | +26.7 |
| The Great Gatsby | 43.4 | 69.4 | +26.0 |
| Treasure Island | 89.5 | 75.9 | -13.6 |
| The Metamorphosis | 72.4 | 62.1 | -10.3 |
| Moby-Dick | 63.7 | 60.1 | -3.6 |

Only three books score easier at the start than overall: *Moby-Dick*, *Treasure Island* and *The Metamorphosis*.

## Why

Openings establish place, mood and voice before anything happens. That means description, and description in nineteenth-century fiction means long sentences with subordinate clauses. Once the plot starts the register drops: dialogue arrives, characters speak in short sentences, average sentence length falls and the score rises with it.

## Files

- `classic_novels_readability.csv` - one row per novel: opening ease, opening grade, whole-book ease, whole-book grade, word count, and the gap.

## Method

- Text: Project Gutenberg plain-text editions, public domain.
- Opening sample: words 120-720 of the body, so it lands in chapter one rather than the licence header.
- Whole book: the entire body text between the START and END markers.
- Sentences split on `. ! ?`; words are alphabetic tokens; syllables by vowel-group counting with silent final *e* removed.
- Flesch Reading Ease = 206.835 - 1.015 x (words / sentences) - 84.6 x (syllables / words).

## Cite this

Archived with a DOI: [10.5281/zenodo.25098521](https://zenodo.org/records/25098521). Licensed CC BY 4.0.

## Links

- Score your own writing: [readability checker](https://strataagent.pythonanywhere.com/tools/readability)
- The full write-up: [The first 600 words of a novel are harder than the rest of the book](https://strataagent.pythonanywhere.com/blog/opening-vs-whole-book-readability)
