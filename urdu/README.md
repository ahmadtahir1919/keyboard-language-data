# Urdu word lists (CC BY-SA 4.0)

Two word-list files made for the **Urdu Keyboard** Android app, derived from the Dakshina dataset v1.0 (Google Research).
Licence: **CC BY-SA 4.0** (see [`../LICENSE`](../LICENSE)).

| File | What it is |
|---|---|
| `ur_words.tsv` | Urdu words with how often they occur, and the Roman Urdu spellings seen for them. Format: `word<TAB>frequency<TAB>roman:weight,...`. 62,996 words (plus 4 header lines that start with `#`). |
| `ur_bigrams.tsv` | For common words, the words that most often follow them. Format: `previous word<TAB>next:count,...`. 14,347 lines (plus 1 header line that starts with `#`). |

## Source and credit

Derived from the **Dakshina dataset v1.0**, Urdu part (https://github.com/google-research-datasets/dakshina), licensed CC BY-SA 4.0.
Word frequencies and word pairs are counted from its Urdu Wikipedia text; Roman spellings come from its Urdu romanisation
lexicons and its human-romanised sentences. Citation: see the [main README](../README.md).

## Changes made to the source data (CC BY-SA 4.0 requires this list)

1. Counted how often each word occurs in the Urdu Wikipedia text of Dakshina (train and validation files).
2. Removed tokens that contain digits or characters that are not Urdu letters. Words that differ only by optional vowel marks or joiner
   characters were merged into the most frequent spelling.
3. Kept words that occur at least 3 times (a one-letter word only if it has a Roman spelling), at most 60,000 words by frequency. Words
   with enough Roman evidence (total weight 2 or more) were added even if they were rarer.
4. Added the Roman spellings from the Dakshina lexicons (train, dev, test) and from its human-romanised sentences (dev, test), at most
   6 per word, each with a weight for how often it was seen.
5. Added a short list of common Roman Urdu spellings for common words, written for this project (CC0, AI-drafted).
   These are part of `ur_words.tsv` and are shared here under CC BY-SA 4.0 together with the rest.
6. Counted word pairs among the 30,000 most frequent words: the 15,000 most frequent words as "previous word", up to 6 following words
   each, only pairs seen at least 4 times.

The program that built these files is part of the Urdu Keyboard project and is not in this repository.

## No warranty

These files are provided "as is" without warranty of any kind, express or implied, as in section 5 of the licence. The Dakshina data
is also provided "as is".
