# Hindi Keyboard data (CC BY-SA 4.0)

Two word files used by the Android app **Hindi Keyboard**. They are published here under **CC BY-SA 4.0**, because they are derived from the Dakshina dataset, which has that licence. You may copy, change and share them, with credit, under the same licence (see `../LICENSE`).

| File | What it is | Format |
|---|---|---|
| `hi_words.tsv` | Hindi words with how often they occur, and common Roman (Hinglish) spellings | `word<TAB>frequency<TAB>roman:weight,...` |
| `hi_bigrams.tsv` | How often one Hindi word follows another | `previous<TAB>next:count,...` |

## Source and credit
Derived from **Dakshina v1.0**, Google Research: https://github.com/google-research-datasets/dakshina (CC BY-SA 4.0). Its Hindi Wikipedia text and its romanisation lexicon were used. Please cite:

> Brian Roark, Lawrence Wolf-Sonkin, Christo Kirov, Sabrina J. Mielke, Cibu Johny, Işin Demirşahin and Keith Hall. 2020. *Processing South Asian Languages Written in the Latin Script: the Dakshina Dataset.* LREC 2020, pages 2413-2423. https://www.aclweb.org/anthology/2020.lrec-1.294

## Changes made
- Words, frequencies and word pairs were counted from the Dakshina Hindi text. Test sentences used for evaluation were left out of the counts.
- Roman spellings come from the Dakshina romanisation lexicon.
- A small number of everyday words and Hinglish spellings were added by hand, and some everyday words were given a minimum frequency so chat words rank above rare words. The words added by hand were written for this project and are not from any other source.

No warranty. The Dakshina data is provided "as is".

Licence: https://creativecommons.org/licenses/by-sa/4.0/
