# Keyboard language data (CC BY-SA 4.0)

Word lists used by Android keyboard apps for South Asian languages typed in the Latin script ("Roman Urdu", "Hinglish", "Banglish").
Each language has its own folder, README, and list of changes.

All files in this repository are published under **[CC BY-SA 4.0](LICENSE)** (the official legal code, copied from
https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt), because they are derived from the Dakshina dataset, which has that licence.
You may copy, change and share them, with credit, under the same licence.

| Folder | Language | Files | Used by |
|---|---|---|---|
| [`urdu/`](urdu/) | Urdu | `ur_words.tsv`, `ur_bigrams.tsv` | Urdu Keyboard |
| [`hindi/`](hindi/) | Hindi | `hi_words.tsv`, `hi_bigrams.tsv` | Hindi Keyboard |
| [`bangla/`](bangla/) | Bangla | `bn_words.tsv`, `bn_bigrams.tsv` | Bangla Keyboard |

Both file types have the same layout in every language:

- `*_words.tsv`: `word<TAB>frequency<TAB>roman:weight,...` (a word, how often it occurs, and the Latin-letter spellings seen for it).
- `*_bigrams.tsv`: `previous word<TAB>next:count,...` (words that most often follow a word).
- Lines that start with `#` are header lines.

## Source and credit

Derived from the **Dakshina dataset v1.0** by Google Research: https://github.com/google-research-datasets/dakshina
(CC BY-SA 4.0). Its text comes from Wikipedia, which is also CC BY-SA. Please cite:

```
@inproceedings{roark-etal-2020-processing,
    title = "Processing {South} {Asian} Languages Written in the {Latin} Script:
    the {Dakshina} Dataset",
    author = "Roark, Brian and
      Wolf-Sonkin, Lawrence and
      Kirov, Christo and
      Mielke, Sabrina J. and
      Johny, Cibu and
      Demir{\c{s}}ahin, I{\c{s}}in and
      Hall, Keith",
    booktitle = "Proceedings of The 12th Language Resources and Evaluation Conference (LREC)",
    year = "2020",
    url = "https://www.aclweb.org/anthology/2020.lrec-1.294",
    pages = "2413--2423"
}
```

## Changes and quality

Each language folder lists the changes made to the source data.
Some Roman spellings come from the source data and may be noisy.

## No warranty

These files are provided "as is" without warranty of any kind, express or implied, as in section 5 of the licence. The Dakshina data
is also provided "as is".
