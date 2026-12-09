# Bangla word lists (derived from Dakshina)

Two word-list files made for the Bangla Keyboard Android app. They are published here because they are derived from data that is
licensed **CC BY-SA 4.0**, and that licence requires derived files to be shared under the same licence.

**Licence of these files: [CC BY-SA 4.0](../LICENSE)** (the official legal code, copied from
https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt).

Some Banglish spellings come from the source data and may be noisy.

## Files

| File | What it is |
|---|---|
| `bn_words.tsv` | Bangla words with how often they occur, and the Banglish (Latin-letter) spellings seen for them. Format: `word<TAB>frequency<TAB>banglish:weight,...`. 135,765 words (plus 4 header lines that start with `#`). |
| `bn_bigrams.tsv` | For common words, the words that most often follow them. Format: `previous word<TAB>next:count,...`. 14,355 lines (plus 1 header line that starts with `#`). |

## Source and credit

Derived from the **Dakshina dataset v1.0** by Google Research, Bangla part
(https://github.com/google-research-datasets/dakshina). The Dakshina README says: "The dataset is licensed under CC BY-SA 4.0."
and "All data is derived from Wikipedia text." The word frequencies and word pairs are counted from its Bangla Wikipedia text; the
Banglish spellings come from its Bangla transliteration lexicons and its human-transliterated sentences.
Wikipedia text is licensed by the Wikimedia Foundation under CC BY-SA 4.0 (Wikimedia Terms of Use, section 7:
https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use). Publishing these files under CC BY-SA 4.0 satisfies both.

Please cite the Dakshina paper (as its README asks):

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

## Changes made to the source data (CC BY-SA 4.0 requires this list)

1. Counted how often each word occurs in the Bangla Wikipedia text of Dakshina (train and validation files).
2. Kept words that occur at least 2 times (a one-letter word only if it appears in the pair data), at most 130,000 words taken by frequency.
3. Removed malformed tokens (for example strings that start with a vowel sign, a hasanta or a sign that must follow a consonant).
   371 such tokens were removed in the last clean-up.
4. Added the Banglish spellings seen for each word in the Dakshina lexicons and transliterated sentences, at most 6 per word,
   with a weight for how often each was seen.
5. Added a short list of common Banglish spellings for common words, written for this project (CC0, AI-assisted).
   The words on this list are given at least a minimum frequency (the frequency of about rank 1,500) so that everyday chat words are not buried. They are part of `bn_words.tsv` and are shared here under CC BY-SA 4.0 together with the rest.
6. Counted word pairs among the 30,000 most frequent words: the 15,000 most frequent words as "previous word", up to 6 following
   words each, only pairs seen at least 4 times.

## No warranty

These files are provided "as is" without warranty of any kind, express or implied, as in section 5 of the licence. Any third-party
content or data is provided "as is", as the Dakshina README also says.
