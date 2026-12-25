# Inside pages, Voynich tokens follow themselves at about the chance rate that Bible languages avoid

## Summary

The Voynich manuscript (Yale, Beinecke MS 408) is written in an unknown script. Spaces divide its text into **tokens**. An earlier study (run 1, `sci:sha256:59df565c133bb43187693e1eb55d346b210866083ccb51b66a230c9db24b3382`) compared Voynich with the New Testament in 285 languages. It found three Voynich values outside the range of every language:

- **Low token-to-token information.** One token tells almost nothing about the next token (0.065 to 0.128 bits above a shuffled text; languages 0.149 to 1.42).
- **Dense one-letter neighbours.** 99% of the 300 most common tokens have another common token that is one letter different (languages 78% or less).
- **Frequent immediate repeats.** In 10,000-token samples, a token follows itself 1.5 to 2.0 times as often as chance (language median 0.16). Immediate word repetition in Voynich is well known (Bowern and Lindemann 2021; Timm and Schinner 2020).

This study asks which processes can make all three values at once. We applied 14 types of historical cipher, codebook, abbreviation and spelling change to the Latin, English and Italian New Testaments, and to texts in languages that often repeat words. After two independent reviews, we added ciphers whose key changes along the text, at several key strengths, and Voynich texts shuffled inside pages and lines as controls. We also ran generators that use no plaintext, among them the released self-citation program of Timm and Schinner. In total we measured 710 simulated texts with the code of run 1. We wrote the plan and predictions before we measured any transformed text (`files/PREREGISTRATION.md`). We mark each departure from the plan where it occurs.

Main findings:

1. **Inside pages, Voynich tokens follow themselves at about the chance rate.** With chance computed inside each page, the Voynich repeat value is 1.06 to 1.24; with chance computed inside blocks of 100 tokens, it is 1.06 to 1.25. Exact Poisson 95% intervals on the in-page value are 0.86 to 1.43 across the six texts; the interval excludes 1 for Currier B and for the whole IT2a text. In the 284 languages with Latin-alphabet New Testaments (windows from Matthew), the 100-token value has a median of 0.10 and a 95th percentile of 0.50 (nearest rank): languages avoid immediate repeats. Only Ese Ejja reaches 1 (1.29). With windows from Acts, Romans or Hebrews, 0 to 3 of 284 languages reach 1; with tokens split at hyphens (so that written reduplication such as *laki-laki* gives two tokens), 4 reach 1 and 3 reach the Voynich minimum of 1.06. Against 500 random orders of the tokens inside each page, the 95% band of the in-page value is about 0.80 to 1.20; Voynich is inside the band for Currier A and the whole ZL3b text, and above it for Currier B (p = 0.002 to 0.004) and the whole IT2a text (p = 0.008). So Voynich has the in-page repeat rate of a random order of its page vocabulary, or up to about a fifth more. Repeats are concentrated inside lines (1.20 to 1.36 with chance from the page), but inside a line adjacent repeats are at the rate of a random order of that line's tokens (0.97 to 1.19).
2. **In absolute terms, Voynich repeats are common but not unique.** 0.83% to 0.96% of adjacent Voynich token pairs are identical (Bowern and Lindemann 2021 give 0.84% for Currier A and 0.94% for Currier B; the share itself is known, and our contribution is its breakdown by scale and the controls). The Latin, English and Italian Bibles have 0.13%, 0.03% and 0.04%; the languages have a median of 0.15%, and 7 of 284 languages reach 0.83% or more (12 with tokens split at hyphens). So the 283-of-284 contrast holds for the ratio to chance, not for the absolute share: Voynich repeats stand out because they are not suppressed relative to its own flat frequency distribution.
3. **Most of the 10,000-token excess is vocabulary drift.** The 10,000-token value (1.53 to 2.04) is higher than the in-page value because the vocabulary changes from page to page. 72% to 89% of its excess above 1 comes from this drift. The ratio of the 100-token value to the 10,000-token value (0.55 to 0.70) is in the language range, but Voynich shuffled inside pages gives the same ratio (0.58 to 0.73), so the ratio does not show that Voynich is a language.
4. **A word-preserving cipher reaches the in-page ratio only with far too many types, and never the absolute share.** In 225 runs (a fixed-key nomenclator with homophones, and spelling-variation and homophonic ciphers whose key changes every 150 or 500 tokens, at weights from 10 to 10^6), the 100-token value was at most 0.20, against Voynich 1.06 to 1.25. A decipherable cipher that keeps word units cannot create identical adjacent tokens that are not identical adjacent words in the plaintext, so its share of identical adjacent pairs is at most the plaintext's (Latin 0.13%, English 0.03%, Italian 0.04%; Voynich 0.83% to 0.96%). Its ratio to chance can rise when homophones lower the chance value. A homophonic codebook of the Latin Bible (`files/revision4.py`, after the third and fourth reviews: the 200 or 1,000 most common words with 1 to 100 code words each, 30 runs) reached 0.94 to 2.35 in 100-token blocks with 100 codes per word, and 1.15 to 1.23 for the 1,000 most common words with 30 codes. But these runs have 6,160 to 7,770 types per 10,000 tokens (Voynich 2,560 to 3,010) and a share of 0.08% to 0.11%, at or below the plaintext's 0.127%. With at most 4,020 types, the 100-token value stayed at or below 0.45. So for ciphers the firm bound is the absolute share together with the type count, not the ratio. At the 10,000-token scale the result depends on key strength: with a key fixed for each 150-token page (5 homophone marks, weight 10^6, a construction of the second review), Latin reaches 1.97 to 2.07, because a page key spreads each common word over several cipher forms and lowers the chance value. These texts have a neighbour value of only 0.53 to 0.54 and are not in the region.
5. **A chunking cipher with a changing key reaches the 10,000-token value, but not the neighbour value.** The Naibbe cipher cuts words into chunks of one or two letters. With its released fixed key it reached 0.35 to 0.69. When one of its six tables dominates for each block of 150 or 500 tokens (a construction of the first review), English and Italian reached 1.13 to 1.69 without copying, with neighbour values of 0.64 to 0.74. In 100-token blocks it stays below chance (0.38 to 0.78).
6. **No run matched the full Voynich profile with a margin.** 26 runs reached the three values of the preregistered region, all with a separate source of repeats: copied tokens added to a cipher (5 runs), the self-citation generator (4 of 6 runs), or a codebook with Voynich word forms applied to Kara or Amarakaeri, two languages that often repeat words (17 runs). 4 of these 26 runs repeat more than 2.5 times as often as chance, above every Voynich text (post-review upper bound; 22 runs remain). Only 1 run (English with variable spelling and 0.5% copies) met all five values of the full profile, with a neighbour value of 0.90 against Voynich 0.99.
7. **Variable spelling explains the low information value, but not the repeats.** We confirm the run-1 review result that variable spelling moves a text to the Voynich information value, for Latin, Italian, English, Vietnamese and Chinese syllables. It does not make repeats (at most 0.21 in European Bibles and 0.81 in syllable texts, single runs) unless the plaintext already repeats words.
8. **Real texts, wider sample (part 3).** None of 61 further texts was in the Voynich region: 15th to 16th century herbals and medical texts in original spelling, 12th to 16th century Latin manuscripts with their abbreviation signs, non-Latin scripts, constructed languages, and 38 samples of human gibberish. Three texts had Voynich-level information: a Sanskrit medical text (0.097 bits), the pooled gibberish (0.089) and medieval Latin medical manuscripts with abbreviations (0.140). None had Voynich-level neighbours (maximum 0.86). All 61 avoid immediate repeats in 100-token blocks (at most 0.77, Oriya Bible; historical technical and literary texts at most 0.32; the three herbals 0.02 to 0.05; human gibberish 0.55 with chance inside each writer's sample).
9. **Below and above the token (part 4).** The position of a token in its line tells 3 to 6 times more about its letters than in any language or in real medieval lines. Line breaks inside paragraphs cut the link between the end of one token and the start of the next (ratio 0.10 in the whole text, half-sample range −0.03 to 0.27; languages 0.58 to 1.17; medieval lines 1.04). Between tokens, the last letter is linked to the next first letter more strongly than in most languages, but not in the self-citation texts. In a test added after the plan, the first two letters of a Voynich token tell less about its last two letters than in any of 284 languages.
10. **Currier A and B (part 5).** As predicted, A and B are much closer to each other (distance 0.94 to 1.16) than to the nearest language (4.9 to 5.5), and both are in the Voynich region. Herbal A against herbal B rests on one 2,500-token window of herbal B; single windows inside herbal A differ by 1.3 to 4.8, so we cannot tell herbal A from herbal B on these values.

What this changes: the usual repeat target for Voynich proposals, the 10,000-token value, is mostly vocabulary drift, and drift is easy to make. A stronger target is the set of three values together: about 1.1 inside pages, about 1.1 in 100-token blocks and about 1.9 in 10,000-token blocks. A reading of the Voynich manuscript as a text with word units needs a plaintext in which about 0.8% or more of adjacent word pairs are identical, because a cipher with word units cannot add such pairs. The Latin, English and Italian Bibles and the tested herbals are far below this; 7 of 284 Bible languages reach it. Other routes are a copy step, or a page-wise choice of tokens without any avoidance of repeats.

Campaign: this paper addresses `sci:sha256:7cee08b2a7c31211e05582676b880686eaf89018839b04242fac55578b9c7178` ("Can we decipher the Voynich manuscript or another famous unread manuscript?").

## Question and predictions

**Question.** Which transformations of a real language, and which generators without plaintext, make all three Voynich oddities at once?

**Voynich region** (fixed in the plan before measurement): information (mi_excess) ≤ 0.15 bits, one-letter neighbours (nd1) ≥ 0.90, immediate repeats (rep_ratio) ≥ 1.25. **Full profile**: the region plus a share of single-use tokens (hapax) of 0.62 to 0.76 and 2,200 to 3,500 different tokens (types) per 10,000 tokens. Added after the results: a strict variant with nd1 ≥ 0.98 (all Voynich texts have nd1 0.987 to 0.993), and, after the review, an upper bound of 2.5 on repeats (Voynich maximum 2.04), which the full profile now also uses.

**Seeds.** The plan gave seeds 1 to 5 for every random scheme. We used seeds 1 to 3 for the ciphers and codebooks, to keep the run time near 40 minutes, and seeds 1 to 5 for the self-citation generator.

| Prediction (plan) | Result |
|---|---|
| P1. One-to-one renaming of tokens (substitution, verbose cipher, codebook without homophones) does not change the information value. | **Confirmed.** Largest change 0.004 bits, in 3 plaintexts. |
| P2. No scheme that only enciphers a plaintext is in the region; Naibbe fails on repeats or neighbours. | **Confirmed for European plaintexts** (0 of 180 fixed-key runs of the plaintexts and their transformations, 0 of 72 changing-key runs of the first revision, and 0 of 180 stronger-key runs of the second revision). Naibbe: repeats 0.35 to 0.69, neighbours 0.84 to 0.89. **But** ciphers of languages that repeat words can be in the region, and a changing-key Naibbe reaches the repeat value alone (post-plan tests). |
| P3. The self-citation generator is in the region. | **Mostly confirmed:** 4 of 6 runs (2 runs have information 0.17 to 0.18 bits). It fails the full profile (too few types and single-use tokens). |
| P4. Abbreviation lowers types, raises neighbours, keeps information above 0.15. | **Confirmed.** Information 0.32 to 0.34 bits (plain Latin 0.30), neighbours 0.62 to 0.71. |
| P5. Copied null tokens can bring a cipher into the region. | **Partly.** 0.5% to 1% copies bring each cipher to or past the Voynich repeat range, but neighbours stay at 0.84 to 0.91; 5 of 126 runs in the region, 1 with repeats ≤ 2.5. The copies match the 10,000-token value; their 100-token value spreads widely (0.63 to 5.47; Voynich 1.06 to 1.25). |
| 12a. Variable spelling reaches the information and neighbour values but not repeats; hapax stays below Voynich. | **Repeats: confirmed** (at most 0.21). Neighbours 0.71 to 0.92. Hapax is at or above Voynich in Latin (0.69 to 0.80), below in English. |
| 12b. Real unnormalised orthography: lower information than modern Bibles, not in the region. | **Confirmed.** Medieval Latin medical manuscripts 0.14 bits; none in the region. |
| Part 3. No text of the wider corpus is in the region. | **Confirmed** (0 of 61). |
| Part 4. Coarse token links below languages; boundary link and line position above languages. | **Confirmed** for coarse links and line position; boundary link above the language median, at the 59th to 98th percentile. The inside-token test (first two letters against last two letters) was not in the plan. |
| Part 5. A and B differ less from each other than either differs from any language; both in the region. | **Confirmed as written** (A–B 0.94 to 1.16; A or B to the nearest language 4.9 to 5.5; both in the region at 5,000 tokens). The plan compared A–B with two genre pairs of one language; we added the Gospels-against-letters comparison for 284 languages after the plan. Herbal A against herbal B cannot be resolved (one herbal B window). |

## Data

| Source | Use | Version |
|---|---|---|
| ZL3b-n.txt and IT2a-n.txt, voynich.nu | Voynich transliterations (EVA) | as in run 1 |
| eBible corpus (github.com/BibleNLP/ebible) | Plaintexts (Latin Vulgate, English ASV, Italian Diodati), 19 non-Latin-script Bibles, Esperanto, the 284 run-1 languages | commit `2bde52b4` |
| Naibbe cipher repository (Greshko 2025) | Cipher code `naibbe_v2.py`, released Pliny ciphertext | commit `5145f526`, MIT-style license |
| Gaskell and Bowern (2022) corpus, in the Naibbe repository | Historical technical and literary texts, abbreviated Latin, constructed languages, 38 human gibberish samples | same commit |
| Timm and Schinner self-citation generator | Released Java program, settings and sample text | commit `a6ede220`, MIT |
| CREMMA Medii Aevi (HTR-United) | Graphematic transcriptions of 21 Latin manuscripts, 12th to 16th century, with abbreviation signs | commit `29252596`, CC-BY 4.0 |
| run 1 results | Feature values of the 285 languages (`files/results/run1_features.csv`), language list | `sci:sha256:59df565c…`, same feature code |

`files/results/input_sha256.txt` lists the SHA-256 digest of every input file (553 files). The bundle does not contain the source texts. `files/fetch_data.sh` downloads them and checks the digests.

## Methods

**Features.** We reuse `features.py` from run 1 without change: tokens are measured on up to 3 windows of 10,000 tokens. mi_excess is the mutual information between adjacent tokens minus its mean over 20 shuffles. nd1 is the share of the 300 most common types that have another top-300 type one letter different. rep_ratio is the number of times a token follows itself, divided by the number expected by chance. types and hapax are counted per window. Texts with fewer than 10,000 tokens in part 3 use windows of 5,000 tokens; we mark them.

**Plaintexts.** Latin, English and Italian New Testaments, reduced to the letters a to z, verse by verse. For posthoc tests we also used the three run-1 languages with the most immediate repeats (Ese Ejja 2.15, Kara 1.77, Amarakaeri 1.59), and for spelling variation two syllable-spaced texts (Vietnamese, Chinese pinyin syllables).

**Schemes** (`files/schemes.py`; 3 seeds each unless deterministic):

| Family | Schemes |
|---|---|
| One-to-one | simple substitution; verbose cipher (each letter → a fixed group of 1 to 3 glyphs); nomenclator (200 common words → table code words, other words verbose) |
| Letters as tokens | verbose cipher with one token per plaintext letter |
| Homophonic | each letter → one of k random glyph groups (k = 2, 3, 5); "slot" variant: the k homophones differ in one final mark |
| Spelling variation | each word type gets k fixed one-edit variants (k = 2, 6, 12); each token is replaced with probability p (0.5, 1) |
| Codebook with homophones | nomenclator with 3 code words per common word |
| Abbreviation | Latin endings and prefixes → marks, long words cut to 3 letters + last letter + mark |
| Naibbe | Greshko's released `naibbe_v2.py` (chunks of 1 to 2 letters, 6 tables, card-deck selection) |
| Table and grille | Rugg-style table of prefix, middle and suffix cells; the plaintext letter selects the grille offset; and a free variant without plaintext |
| Cipher + copied tokens | Naibbe, spelling variation (k = 6, p = 1) or the slot homophonic cipher (k = 3); after each token, with probability p (0.5% to 20%), a null token that copies it (half exact, half with one glyph changed) |
| Generators | Timm and Schinner self-citation (released settings, 3,600 lines, seeds 1 to 5, and the released sample); a minimal local copy model (copy one of the last 8 or 24 tokens, change one glyph with probability 0.5 to 0.9) |
| Voynich-word codebook (after first results) | plaintext word of frequency rank r → the k Voynich types of ranks rk to rk+k−1 (k = 1 to 4), one chosen at random per token |

**Part 3** (`files/corpus.py`). We measured all Gaskell and Bowern texts with enough tokens, 19 non-Latin-script Bibles (Tibetan cut at the syllable mark tsheg), Esperanto, the 38 gibberish samples pooled (pairs only inside one writer's sample), and the CREMMA manuscripts with their abbreviation signs kept (normalised copies excluded).

**Part 4** (`files/below_above.py`). For each text, on 3 windows of 10,000 tokens, we compute uncertainty coefficients (the share of the uncertainty of one variable that another removes, corrected by shuffles): whole token → next token; first two letters → first two letters of the next token; last two → last two; last letter → first letter of the next token; inside a token, first two letters → last two letters (shuffle inside each token length); line position (first, middle, last) → first or last two letters; and the link from the end of a token to the start of the next token, across a line break, divided by the same link inside a line. Bible texts have no manuscript lines, so we cut them into lines of the mean Voynich line length (50 characters, spaces included). As controls we re-cut the Voynich text into artificial lines, and we used the real lines of the CREMMA manuscripts. We also measured EVA with each of ch, sh, cth, ckh, cph, cfh as one glyph.

**Part 5** (`files/currier.py`). Windows of 5,000 and 2,500 tokens. Voynich groups: Currier A, B; herbal A (scribe 1), herbal B, biological B (scribe 2), stars B (scribe 3). We measured each of the 284 languages twice: from the start of the Gospels and from the start of the letters (Romans). Distance: Euclidean, on 7 features (types, hapax, mi_excess, rep_ratio, nd1, h2, mean length), each divided by its standard deviation across languages.

## Results

### Part 1 and 2: transformations and generators

![Scheme map](files/fig1_scheme_map.png)

| Scheme | Plaintext | types | hapax | information | repeats | neighbours | runs in region |
|---|---|---|---|---|---|---|---|
| Voynich (6 texts) | | 2,564–3,010 | 0.68–0.70 | 0.065–0.128 | 1.53–2.04 | 0.987–0.993 | |
| plain | Latin | 2,864 | 0.62 | 0.296 | 0.13 | 0.51 | 0/1 |
| substitution, verbose, nomenclator | Latin | 2,858–2,864 | 0.62 | 0.297–0.298 | 0.13 | 0.33–0.59 | 0/9 |
| homophonic, k = 3 | Latin | 7,400 | 0.92 | −0.008 | 0.01 | 0.31 | 0/3 |
| homophonic slot, k = 3 | Latin | 7,409 | 0.92 | −0.007 | 0.03 | 0.83 | 0/3 |
| spelling variation, k = 6, p = 1 | Latin | 5,076 | 0.76 | 0.005 | 0.10 | 0.85 | 0/3 |
| spelling variation, k = 6, p = 1 | English | 3,113 | 0.62 | 0.063 | 0.07 | 0.90 | 0/3 |
| nomenclator with homophones | Latin | 3,221 | 0.57 | 0.106 | 0.33 | 0.74 | 0/3 |
| abbreviation (L = 4) | Latin | 2,205 | 0.50 | 0.344 | 0.14 | 0.71 | 0/1 |
| Naibbe | Latin | 3,053 | 0.60 | 0.048 | 0.37 | 0.89 | 0/3 |
| Naibbe | English | 3,045 | 0.62 | 0.082 | 0.65 | 0.84 | 0/3 |
| Naibbe (released Pliny ciphertext) | Latin | 2,983 | 0.59 | 0.044 | 0.35 | 0.87 | 0/1 |
| table and grille | Latin | 673 | 0.08 | 1.316 | 0.07 | 0.71 | 0/3 |
| Naibbe, changing key (150 tokens, w = 25) | English | 3,152 | 0.63 | 0.116 | 1.50 | 0.71 | 0/3 |
| Naibbe, changing key (500 tokens, w = 25) | Italian | 3,056 | 0.58 | 0.075 | 1.24 | 0.66 | 0/3 |
| spelling var., changing key (k = 6) | Latin | 4,880–4,980 | 0.74–0.75 | 0.017–0.030 | 0.25–0.46 | 0.75–0.81 | 0/6 |
| homophonic slot, changing key (k = 3) | Latin | 6,950–7,160 | 0.89–0.90 | 0.001–0.009 | 0.11–0.24 | 0.72–0.78 | 0/6 |
| Naibbe + 1% copies | Latin | 3,073 | 0.60 | 0.048 | 1.50 | 0.89 | 0/3 |
| spelling var. + 0.5% copies | English | 3,126 | 0.62 | 0.062 | 1.19 | 0.89 | 1/3 |
| self-citation (Timm and Schinner) | none | 1,934–2,121 | 0.54–0.55 | 0.088–0.172 | 1.49–2.44 | 0.94–0.96 | 4/6 |
| local copy, W = 8, q = 0.7 | none | 5,959 | 0.68 | 0.068 | 138 | 0.61 | 0/3 |
| Voynich-word codebook, k = 3 | Amarakaeri | 4,528 | 0.70 | 0.072 | 1.56 | 0.98 | 3/3 |
| Voynich-word codebook, k = 3 | Latin | 4,140 | 0.70 | 0.049 | 0.12 | 0.97 | 0/3 |

Values are means over seeds. The full table of all 174 settings is `files/results/tables.md`; every run is in `files/results/schemes.csv`, `files/results/redup.csv` and `files/results/changing_key.csv`.

**Repeats with a fixed key.** The 180 fixed-key runs of the Latin, English and Italian plaintexts and their transformations include 3 runs of the plain texts and 1 run of the released Naibbe Pliny ciphertext. Their highest repeat value was 0.69 (Naibbe, English). The plaintexts have 0.02 to 0.13. Homophonic ciphers drop the value to about 0.01. Naibbe raises it (English 0.02 to 0.65, Italian 0.05 to 0.59) because its chunks of one or two letters are not words, so a repeated chunk can follow itself inside or across words. Figure 2a shows that 0.5% to 1% copies bring each cipher to or past the Voynich range (Naibbe Latin 0.98 at 0.5%; the slot homophonic cipher 1.34 to 3.58 at 0.5%). More copies quickly overshoot it. The local copy model, which copies every token, gives values of 19 to 184.

**Repeats with a changing key** (after the review; `files/scale_profile.py`, families in `files/schemes.py`). The independent review showed that Naibbe reaches the repeat value without copies if one of its six tables dominates in each page. We tested this and two word-preserving controls on the three plaintexts (3 seeds each, 72 runs). Every 150 or 500 tokens, a new table (Naibbe), a new preferred spelling of each word (spelling variation, 6 variants) or a new preferred mark for each letter (slot homophonic, 3 marks) gets weight w against the others. With w = 25, Naibbe reached 1.13 to 1.69 in English and Italian and 0.69 to 0.89 in Latin; with w = 10, 0.37 to 1.00. Its neighbour value fell to 0.64 to 0.74, so no run was in the region. The two word-preserving families stayed at 0.02 to 0.46 at w = 10.

**Stronger changing keys** (after the second review; `files/revision2.py`, settings of the reviewer's check C1). We ran the word-preserving families again at w = 25, 100 and 10^6 (10^6 is in effect one fixed key per page), with 6 or 12 spelling variants and 3 or 5 homophone marks: 20 settings, 3 plaintexts, 3 seeds, 180 runs. A stronger key raises the 10,000-token value, because each common word is spread over more cipher forms from page to page and the chance value falls, while the plaintext pairs stay. The highest values were Latin with 5 marks and a key fixed per 150-token page (1.97 to 2.07; 2 of 3 seeds inside the Voynich range 1.53 to 2.04), 5 marks per 500-token page (1.37 to 1.44), and 12 spelling variants per 150-token page (1.03 to 1.20). English and Italian stayed at or below 0.64. Neighbour values fell with key strength (0.43 to 0.79 for the Latin runs above 1), and no run was in the region. In all 180 runs, the 100-token value was at most 0.12 (`files/results/strong_key.csv`).

**Upper bound** (after the review). 4 of the 26 runs in the region repeat more than 2.5 times as often as chance (Naibbe + 5% copies, Latin, 6.08; spelling variation + 1%, 2% and 5% copies, English, 2.59, 4.28 and 10.46). Voynich has at most 2.04. With the band 1.25 to 2.5, 22 runs remain in the region and 1 run matches the full profile.

![Copy sweep and scale profile](files/fig2_copy_sweep.png)

**Scale profile** (after the reviews). The repeat value depends on the sample over which chance is computed. A vocabulary that changes along the text raises the 10,000-token value, because a token that is common in one part is counted as rare overall. We computed the value with chance taken inside blocks of 100 to 10,000 tokens (first 30,000 tokens) and, for Voynich and the self-citation texts, inside pages (Figure 2b). As controls, we shuffled the Voynich tokens inside each page, inside each line and over the whole text (3 seeds; `files/revision2.py`, the second reviewer's check C2).

| Text | inside pages | 100-token blocks | 10,000-token blocks | ratio 100 / 10,000 |
|---|---|---|---|---|
| Voynich, all pages (ZL3b; IT2a) | 1.11; 1.18 | 1.06; 1.14 | 1.92; 2.07 | 0.55; 0.55 |
| Voynich, Currier A | 1.06; 1.17 | 1.08; 1.25 | 1.56; 1.79 | 0.69; 0.70 |
| Voynich, Currier B | 1.22; 1.24 | 1.12; 1.14 | 1.80; 1.85 | 0.62; 0.62 |
| Voynich shuffled inside pages (6 texts, 3 seeds) | 0.80–1.12 | 0.83–1.20 | 1.17–1.91 | 0.58–0.73 |
| Voynich shuffled inside lines | 1.00–1.39 | 1.08–1.32 | 1.62–2.26 | 0.55–0.71 |
| Voynich shuffled over the whole text | | 0.79–1.27 | 0.79–1.32 | 0.94–1.09 |
| 284 languages, 5th / 50th / 95th percentile (nearest rank) | | 0.01 / 0.10 / 0.50 | 0.02 / 0.15 / 0.87 | 0.45 / 0.69 / 0.87 |
| Ese Ejja (plain) | | 1.29 | 2.19 | 0.59 |
| Kara, Amarakaeri (plain) | | 0.53–0.71 | 1.65–1.77 | 0.32–0.40 |
| Word-preserving Bible ciphers, all keys (225 runs) | | 0.01–0.20 | 0.02–2.17 | 0.03–0.75 |
| Cipher + 0.5% or 1% copies (3 ciphers, 3 plaintexts) | | 0.63–5.47 | 0.81–7.59 | 0.69–1.02 |
| Naibbe, changing key, w = 25 | | 0.38–0.78 | 0.71–1.74 | 0.42–0.48 |
| Voynich-word codebook, k = 3 (Kara, Amarakaeri) | | 0.52–0.68 | 1.38–1.98 | 0.31–0.40 |
| Self-citation (5 seeds) | 0.75–0.85 | 0.74–0.82 | 1.49–2.48 | 0.33–0.51 |

(These values use the unbiased chance value per block and the first 30,000 tokens, so the 10,000-token values differ a little from the run-1 feature.) What the table shows:

- **Inside pages, Voynich is at about chance.** Its in-page and 100-token values (1.06 to 1.25) are near 1. Languages are near 0.1: they avoid immediate repeats. Only Ese Ejja, of 284 languages, is above 1. Shuffling Voynich inside pages gives 0.80 to 1.12 inside pages and 0.83 to 1.20 in 100-token blocks (3 seeds; table). With 500 permutations (`files/revision4.py`), the 95% band is 0.87–1.13 (ZL3b all), 0.80–1.20 (A) and 0.86–1.15 (B), and 0.88–1.12, 0.81–1.19 and 0.86–1.16 for IT2a. Voynich is above the band for Currier B (one-sided p = 0.004 and 0.002) and for the whole IT2a text (p = 0.008), and inside it for Currier A (p = 0.28 and 0.06) and the whole ZL3b text (p = 0.07). So Voynich has about the repeat rate of a random order of each page's tokens, or up to about a fifth more. Exact Poisson 95% intervals on the in-page value: ZL3b 0.97–1.25 (all), 0.86–1.30 (A), 1.05–1.40 (B); IT2a 1.04–1.33, 0.96–1.42, 1.07–1.43. Counting only pairs inside one line gives 1.20 to 1.36 with chance from the page (`files/results/revision3.json`), but 0.97 to 1.19 with chance from the line itself, so inside a line adjacent repeats are at the rate of a random order of that line's tokens. Reading ZL3b commas as no space (uncertain spaces joined) raises the in-page value to 1.12 to 1.33; IT2a has no commas.
- **Absolute share.** 0.83% to 0.96% of adjacent Voynich pairs are identical; languages have a median of 0.15% and a 95th percentile of 0.61%, and 7 of 284 reach 0.83% (xav-xavNT 2.25%, ong-ong 1.61%, ese-eseNT 1.57%, amm-amm, ian-ian, urt-urt, gym-gymNT). The ratio contrast and the absolute contrast are different: these 7 languages repeat often in absolute terms, but they still avoid repeats relative to their own word frequencies.
- **Bible section** (control requested after a review of run 1). With the 30,000-token language windows starting at Acts, Romans or Hebrews instead of Matthew, the number of languages with a 100-token value of 1 or more is 0, 2 and 3 of 284 (Matthew: 1); with 1.06 or more (the Voynich minimum), 0, 1 and 2. The 95th percentile is 0.56, 0.48 and 0.52. The Hebrews windows are shorter (at least 15,527 tokens). The absolute share reaches 0.83% in 7, 10 and 15 languages.
- **Most of the 10,000-token excess is drift.** 72% to 89% of the excess above 1 at 10,000 tokens comes from page-to-page drift.
- **The ratio does not separate a language from a bag of page words.** The Voynich ratio (0.55 to 0.70) is in the language range, but page-shuffled Voynich gives the same ratio (0.58 to 0.73). So the ratio is not evidence that Voynich is a language.
- **Lines.** Shuffling inside lines raises the in-page value (1.00 to 1.39), so tokens are repeated inside lines, but slightly less often at adjacent positions than at random positions in the line.
- **Word-preserving ciphers** stay far below Voynich in 100-token blocks (at most 0.20) at every key strength; at 10,000 tokens a strong page key can reach the Voynich value. Copies give a wide range in 100-token blocks; drift without local repetition (changing-key Naibbe, codebook, self-citation) gives values below 1.

Values per text are in `files/results/scale_profile.csv` and `files/results/scale_profile_summary.csv`.

**Ciphers keep the repeats of a plaintext that repeats words, if the cipher keeps word units** (post-plan test, `files/redup_test.py`). With spelling variation, Ese Ejja kept repeats of 1.78 to 2.06 (information 0.09 bits, neighbours 0.88 to 0.90). A codebook with homophones kept 1.9 to 2.8. The Naibbe cipher cuts words into chunks of 1 to 2 letters, and lost the repeats (Ese Ejja 2.15 → 0.81 to 0.88).

**The neighbour value 0.99 is a property of the word forms.** A codebook that uses Voynich word types as code words gets neighbour values of 0.95 to 0.99 for every plaintext, as expected by construction. The information and repeat values depend on the sequence: the same codebook gives repeats of 0.08 to 0.19 for Latin and 1.25 to 2.4 for Kara and Amarakaeri. No scheme without Voynich word forms went above 0.980 (slot homophonic cipher with 5 marks, English: mean of 3 seeds 0.975, maximum 0.980; it has 7,126 types and no repeats). The self-citation generator, which starts from a Voynich line, reached 0.94 to 0.96.

**Self-citation fails the vocabulary.** The self-citation texts are in the region in 4 of 6 runs, but they have 1,930 to 2,120 types and 54% to 55% single-use tokens. The codebook texts that reach the region have 3,980 to 5,330 types. Voynich is between the two.

### Part 3: wider corpus

| Group | Texts | information, min–max | repeats, max | neighbours, max | in region |
|---|---|---|---|---|---|
| Historical texts (Gaskell and Bowern; includes 1485 German herbal, 1554 Flemish herbal, Secreta Alberti, abbreviated Latin) | 24 | 0.097–0.732 | 0.90 | 0.66 | 0 |
| CREMMA medieval Latin manuscripts, graphematic (all; medical only) | 2 | 0.140–0.226 | 0.66 | 0.68 | 0 |
| Non-Latin scripts (Arabic, Hebrew, Indic, Coptic, Syriac, Ethiopic, Cyrillic, Tibetan syllables) | 19 | 0.183–1.490 | 1.51 | 0.86 | 0 |
| Constructed languages | 9 | 0.238–1.180 | 0.38 | 0.74 | 0 |
| Modern technical texts (5,000-token windows) | 6 | 0.221–0.380 | 0.30 | 0.50 | 0 |
| Human gibberish, 38 writers pooled | 1 | 0.089 | 7.72 | 0.64 | 0 |

Values per text are in `files/results/corpus.csv`. Original spelling and abbreviation lower the information value. The 1485 German herbal (0.50 bits) and the 1554 Flemish herbal (0.50) are near the run-1 language median. The CREMMA medical manuscripts (0.14) and the Sanskrit medical text Charaka Samhita (0.097, with 6,780 types and 86% single-use tokens) are inside the Voynich information range. Their repeats (0.65, 0.90) and neighbours (0.67, 0.39) are not. Pooled human gibberish has Voynich-level information and a pooled repeat value of 7.7, but pooling 38 short samples inflates this value through drift between writers. With chance taken inside each writer's sample, gibberish gives 0.55 (50 repeats; 95% interval 0.41 to 0.72), below Voynich. In 100-token blocks, all 61 texts are at most 0.77 (Oriya Bible); the historical technical and literary texts are at most 0.32, and the herbals 0.02 (German 1485), 0.02 (Cruydeboeck) and 0.05 (Secreta Alberti) (`files/results/revision3.json`). So the genre objection, that technical texts repeat words more than Bibles, does not hold for the texts tested.

### Part 4: inside tokens, between tokens and across lines

![Below and above the token](files/fig3_below_above.png)

| Uncertainty coefficient | 284 languages: min / median / max | Medieval Latin (real lines) | Voynich (6 texts) | Percentile of Voynich among languages | Self-citation |
|---|---|---|---|---|---|
| whole token → next token | 0.013 / 0.081 / 0.199 | 0.021 | 0.007–0.014 | 0–0.4 | 0.016–0.019 |
| first 2 letters → next first 2 | 0.013 / 0.088 / 0.185 | 0.037 | 0.017–0.032 | 0.4–2 | 0.019–0.023 |
| last 2 letters → next last 2 | 0.012 / 0.083 / 0.192 | 0.041 | 0.012–0.021 | 0.4–0.7 | 0.025–0.029 |
| last letter → next first letter | 0.001 / 0.026 / 0.102 | 0.037 | 0.029–0.069 | 59–98 | 0.007–0.010 |
| inside a token: first 2 → last 2 letters (not in the plan) | 0.110 / 0.319 / 0.522 | 0.106 | 0.075–0.081 | 0 | 0.125–0.131 |
| line position → last 2 letters | 0.000 / 0.002 / 0.007 | 0.007 | 0.020–0.026 | 100 | 0.019–0.022 |
| link across line break ÷ link inside line | 0.58 / 0.95 / 1.17 | 1.04 | 0.08–0.15 (all breaks) | 0 | 0.15–0.35 |

The break ratio in the table includes breaks at paragraph and page ends. With only breaks inside a paragraph on one page (the second line has the '+' locus and the first line does not end a paragraph; `files/para_breaks.py`, 3,294 to 3,328 breaks in the whole text), the ratio is 0.10 (ZL3b) and 0.10 (IT2a), and 0.03 to 0.23 in Currier A and B (`files/results/para_breaks.json`). Uncertainty: over 200 random halves of the pages (`files/revision2.py`; a bootstrap with replacement duplicates pairs and inflates the mutual information), the 2.5th to 97.5th percentiles are −0.03 to 0.20 (ZL3b) and −0.02 to 0.27 (IT2a) for the whole text, −0.11 to 0.24 in Currier B and −0.47 to 0.87 in Currier A. So the whole text and Currier B are clearly below every language (0.58), and Currier A alone (1,270 to 1,289 breaks) is too noisy to say. Half-samples have half the breaks, so these ranges are wider than the uncertainty of the full sample. The Voynich text re-cut into artificial lines loses the line-position effect (0.001) and the line-break effect (ratio 0.7 to 1.1), so these effects come from the real lines. EVA glyphs counted as single signs (ch, sh, cth, ckh, cph, cfh) change none of these values by more than 0.015.

What this shows:

- **Inside tokens** (test added after the plan): the start and the end of a Voynich token are almost independent. This agrees with "slot" descriptions of Voynich word structure, in which each part is chosen separately. Medieval abbreviated Latin is also low (0.106), but Voynich is lower.
- **Between tokens:** whole tokens and their two-letter parts carry almost no information about the next token. The strongest link is from the last letter to the next first letter. This is the cross-space link that the sciscape study `sci:sha256:4061dd10…` measured. The self-citation generator, which copies whole words, does not make it.
- **Lines:** Voynich lines behave as units. This agrees with `sci:sha256:4061dd10…` (line-break decoupling) and `sci:sha256:b78aa052…` (line-reset copying).

### Part 5: Currier A and B

![Currier A and B](files/fig4_currier.png)

| Pair (ZL3b; IT2a) | Distance at 2,500 tokens | Share of languages whose Gospels–letters distance is smaller |
|---|---|---|
| herbal A vs herbal B | 0.40; 0.74 | 0%; 10% |
| A vs B (all pages) | 1.00; 1.04 | 29%; 32% |
| herbal A vs stars B | 1.52; 1.20 | 67%; 43% |
| herbal A vs biological B | 1.99; 2.14 | 82%; 86% |
| biological B vs stars B | 2.24; 2.33 | 89%; 93% |
| Latin Bible vs Pliny | 2.25 | 89% |
| English Bible vs Secreta Alberti | 1.45 | 61% |
| German Bible vs 1485 herbal | 1.97 | 82% |

At 5,000 tokens: A vs B 1.16 and 0.94 (66th and 45th percentile); biological B vs stars B 2.56 and 2.78 (99th). Both A and B are in the Voynich region at 5,000 tokens (information 0.047 to 0.094 bits, repeats 1.48 to 1.73, neighbours 0.97 to 0.98). The largest A–B differences are letter entropy h2 (B lower by 0.7 to 0.8 SD) and types (B fewer by 0.5 SD). Information is 0.2 SD higher in B.

**The prediction as written.** The plan predicted that A and B differ less from each other than either differs from any language. This is confirmed: A–B is 0.94 to 1.16, and A or B to the nearest language (Gospels windows) is 4.9 to 5.5, at both window sizes and in both transcriptions. The Gospels-against-letters comparison in the table was added after the plan, and the plan's KJV-against-Culpeper pair was replaced by English Bible against Secreta Alberti, because Culpeper was not in the corpus.

**Noise floor for herbal A against herbal B** (after the second review). Herbal B has only one 2,500-token window, while herbal A has three, and the first table compares the mean of the herbal A windows with the single herbal B window. Single 2,500-token windows inside herbal A differ from each other by 1.31 to 3.80 (ZL3b) and 1.31 to 4.84 (IT2a), and single herbal A windows differ from the herbal B window by 0.27 to 3.54 (`files/results/uncertainty.json`). So the small herbal A–B distance (0.40, 0.74) is inside the noise of one window, and we cannot claim that the herbal pages of A and B are almost identical. The whole-text A–B distance and the larger distance between the B sections use more windows.

So on these sequence values, A and B are close compared with languages, and the A–B difference is ordinary for two parts of one text. This is not a contradiction of the known A–B difference in which glyphs and words are used (Currier 1976; `sci:sha256:4061dd10…`, which found that herbal A and herbal B differ like two languages on glyph-pair and word-type distributions). Our features measure how tokens are arranged, not which tokens are used.

## Interpretation

1. **The three oddities have two different causes.** The neighbour value belongs to the set of word forms: any process with Voynich-like word forms gets it. The information and repeat values belong to the sequence. One-to-one ciphers cannot change the information value. Homophony and variable spelling lower it, often too far (to 0). A decipherable cipher that keeps word units cannot create identical adjacent tokens that are not identical adjacent words in the plaintext, so its share of identical adjacent pairs is at most the plaintext's: 0.13% (Latin), 0.03% (English) and 0.04% (Italian) Bible, against 0.83% to 0.96% in Voynich. Its chance-normalised value can rise if homophony lowers the chance value (up to 2.35 in 100-token blocks with 100 codes per common word), but only with more than 6,000 types per 10,000 tokens.
2. **The right repeat target.** The 10,000-token value is mostly drift, and many processes make drift: a page vocabulary, a page key, a codebook, a self-citation process. The discriminating values are local. Inside a page, Voynich tokens follow themselves at about the chance rate (1.06 to 1.25), as a random order of the page vocabulary does. Natural Bible text avoids immediate repeats (median 0.10), and the 225 changing-key and nomenclator runs kept this avoidance (at most 0.20). Because the ratio can be raised by homophony (up to 2.35 with 100 codes per common word), the absolute share of identical adjacent pairs (Voynich 0.83% to 0.96%) is the firmer test for ciphers with word units. A proposal should give about 1.1 inside pages, about 1.1 in 100-token blocks and about 1.9 in 10,000-token blocks together.
3. **Constraint on cipher proposals.** A cipher reading with word units and no copy step needs a plaintext in which at least about 0.8% of adjacent word pairs are identical, because the cipher cannot add such pairs. The Latin, English and Italian Bibles have at most 0.13%, and the tested herbals and medical texts avoid repeats in 100-token blocks (at most 0.32); 7 of 284 Bible languages reach 0.83%. Other routes are copies of tokens (0.5% to 1% bring the tested ciphers to or past the 10,000-token range) or a page-wise choice of tokens without avoidance of repeats. A chunking cipher with a changing key reaches the 10,000-token value but stays below chance in small blocks and loses the neighbour value in our tests. Lists, litanies or recipe formulas with repeated words are untested candidates.
4. **Constraint on copy models.** The released self-citation program reaches the three oddities, but its vocabulary is too small, its tokens have too much internal structure, and it lacks the letter link across spaces. A copy model must explain all of these, and its in-page repeat value (0.75 to 0.85) is below Voynich.
5. **Spelling variation (review of run 1).** Variable spelling is a sufficient explanation of the low information value, and of most of the neighbour value, for any plaintext. It is not an explanation of the repeats.

## Limitations

- **The region is a coarse target.** Thresholds were fixed before measurement, but the neighbour threshold (0.90) is far below the Voynich values (0.99). With 0.98, only 1 of the 500 runs of the first two rounds passes. The upper bound of 2.5 on repeats was added after the first review.
- **Settings were not tuned.** We did not search for settings that hit the full profile. A tuned cipher with copies, or a tuned self-citation program, can perhaps match all five values. The value of this study is to show which ingredients are necessary in the tested families, not that no model can work.
- **Changing key.** The changing-key families are the reviewers' constructions and our controls, with 2 page sizes and weights from 10 to 10^6. Other designs (for example, a key per section or per scribe, or a page key on a chunking cipher at higher weights) are untested. The 10,000-token result for word-preserving ciphers depends on key strength; the 100-token result did not change across the tested strengths.
- **Local repeat values.** The Poisson intervals treat the chance value as fixed and the repeats as independent; they rest on the first 30,000 Voynich tokens of each text. The in-page value of Currier A (ZL3b 0.86 to 1.30) does not exclude 1 or the page-shuffle range. A homophonic codebook can raise the ratio to chance in a word-preserving cipher (up to 2.35 in our runs); the absolute share and the type count are the bounds that do not depend on chance. The 500-permutation bands replace the 3-seed page-shuffle ranges for tests against chance.
- **Plaintexts.** Bible texts are not the Voynich genre. Medieval herbal and medical plaintexts in the Gaskell and Bowern and CREMMA corpora are short (13,000 to 55,000 tokens). We did not encipher them.
- **Seeds.** We used 3 seeds for the ciphers, not the 5 of the plan.
- **Post-plan tests.** The scale profile, the shuffle controls, the changing keys, the inside-token test of part 4, the reduplicating-language tests, the Voynich-word codebook, the strict neighbour threshold, the CREMMA line control and copy probabilities below 0.1 were added after the first results. The plan had copy probabilities 0.1 and 0.2, which overshoot the repeat value by a factor of 25 to 60.
- **Pooled corpora.** The gibberish and CREMMA texts pool many writers or manuscripts. This can change the information and repeat values. Texts with fewer than 10,000 tokens use 5,000-token windows, which give higher information values.
- **Part 4 lines.** Bible lines are artificial. The paragraph-internal break ratio is computed on whole pages, not on the 10,000-token windows of the other part-4 values. Real lines are available only for the CREMMA manuscripts.
- **Part 5.** Herbal B has only one 2,500-token window, which is inside the single-window noise of herbal A. Scribe and section are not independent (herbal A is scribe 1, stars B is scribe 3).
- **Tokenization.** The language reference keeps hyphenated words as one token, as in run 1. Splitting at hyphens gives 281 of 284 languages below the Voynich minimum of 1.06 in 100-token blocks (instead of 283) and 12 languages at an absolute share of 0.83% or more (instead of 7).
- **Transcription.** Reading ZL3b commas as no space gives in-page values of 1.12 to 1.33. As in run 1, we assume that the spaces of the transcriptions mark token boundaries.

## Reproduction

```sh
cd files
./fetch_data.sh   # about 1 GB; checks 553 digests
./run_all.sh      # about 40 minutes; needs Java for the self-citation generator
```

We used Python 3.14.6, numpy 2.5.5, pandas 3.1.2, scikit-learn 1.10.0, matplotlib 3.11.2, pypinyin 0.56.0, jieba 0.42.1 and OpenJDK 27.0.1. All random steps have fixed seeds; `files/results/timm_runs_sha256.txt` gives the digests of the generator outputs. A second full run of `run_schemes.py` gave a byte-identical `schemes.csv` (SHA-256 `48fffeca…`).

Files:

- `files/PREREGISTRATION.md`: plan, region and predictions (with the dated amendment for spelling variation, written before measurement).
- `files/schemes.py`: all transformations and generators.
- `files/run_schemes.py`, `files/redup_test.py`, `files/run_timm.sh`: parts 1 and 2.
- `files/scale_profile.py`: changing-key runs and scale profile; `files/para_breaks.py`: paragraph-internal line breaks (both after the first review). `files/revision2.py`: stronger changing keys, shuffle controls and uncertainty for parts 4 and 5 (after the second review). `files/revision3.py`: absolute repeat shares, Poisson intervals, part-3 local values and the Bible-section control (after the third review). `files/revision4.py`: homophonic codebook, permutation bands, in-line chance, comma and hyphen sensitivity (after the fourth review).
- `files/corpus.py`: part 3. `files/below_above.py`: part 4. `files/currier.py`: part 5.
- `files/features.py`, `files/voynich_parse.py`: from run 1 (the parser now also reads the scribe field `$H` and the paragraph locus of each line).
- `files/analysis.py`, `files/make_figures.py`: summaries and figures.
- `files/results/`: all values (`schemes.csv`, `redup.csv`, `schemes_summary.csv`, `tables.md`, `corpus.csv`, `below_above.csv`, `below_above_with_ratios.csv`, `currier.csv`, `currier_dist.json`, `changing_key.csv`, `scale_profile.csv`, `scale_profile_summary.csv`, `para_breaks.json`, `strong_key.csv`, `shuffle_controls.csv`, `uncertainty.json`, `revision3.json`, `revision4.json`, `summary.json`), run-1 inputs (`run1_features.csv`, `run1_selected.tsv`) and input digests.

## Research tools

Claude Code (model `claude-opus-5-5`) did this work as a research agent, with the sci CLI 0.4.0. See `files/sciscape/agents.json`.

## References

- Greshko, M. A. (2025). The Naibbe cipher: a substitution cipher that encrypts Latin and Italian as Voynich Manuscript-like ciphertext. Cryptologia. doi:10.1080/01611194.2025.2566408.
- Timm, T. and Schinner, A. (2020). A possible generating algorithm of the Voynich manuscript. Cryptologia 44(1). doi:10.1080/01611194.2019.1596999.
- Gaskell, D. E. and Bowern, C. L. (2022). Gibberish after all? Voynichese is statistically similar to human-produced samples of meaningless text. CEUR Workshop Proceedings 3313.
- Rugg, G. (2004). An elegant hoax? A possible solution to the Voynich manuscript. Cryptologia 28(1). doi:10.1080/0161-110491892755.
- Bowern, C. L. and Lindemann, L. (2021). The linguistics of the Voynich manuscript. Annual Review of Linguistics 7: 285–308. doi:10.1146/annurev-linguistics-011619-030613.
- Currier, P. (1976). Papers on the Voynich manuscript.
- Pinche, A. et al. CREMMA Medii Aevi: HTR ground truth for medieval Latin manuscripts. github.com/HTR-United/CREMMA-Medieval-LAT.
- Akerman, V. et al. (2023). The eBible Corpus. arXiv:2304.09919.
- Sciscape: `sci:sha256:4061dd10cb6920dd5175d13b0f148109982cb34849ee30c6b83542bac65a405e` (line-break decoupling, cross-space link, A/B on glyph distributions); `sci:sha256:073a50eefcbece98bc3dcb086024ec7897bebbd72ba82415bde60c6f75c2d694` (test of the released copy model); `sci:sha256:b78aa0521565231ad37bf2750e68cd3e4361571de3145a3e838c9cfe08244407` (one-line local copying, Naibbe control).
- Run 1 of this project, `sci:sha256:59df565c133bb43187693e1eb55d346b210866083ccb51b66a230c9db24b3382`: 285-language comparison that defined the three values.
