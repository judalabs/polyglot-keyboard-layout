# PolyGLoT keyboard layout

A multilingual ergonomic thumb-alpha keyboard layout designed as a foundation for language-specific optimization.

PolyGLoT is an experimental keyboard layout designed to establish a balanced ergonomic foundation across multiple languages, while maintaining a consistent architecture that can be further optimized for individual languages.

Its current scope includes English, Portuguese, Spanish, French, Italian, and German.

Its design focuses on:
- Low same-finger usage.
- Efficient hand alternation.
- Comfortable inward rolls.
- Reduced outward rolls and redirects.
- Balanced finger workload.

Base Layer
<img width="1195" height="454" alt="image" src="https://github.com/user-attachments/assets/9bfa6faf-665e-41a0-bd34-92a010bf1722" />

Accents - Mainly Portuguese, Spanish and French
<img width="1195" height="454" alt="image" src="https://github.com/user-attachments/assets/8829ea0a-608c-4829-a834-4a735d915006" />

Accents - Mainly French & German
<img width="1195" height="454" alt="image" src="https://github.com/user-attachments/assets/1d5acb34-9b0a-4af3-ae33-f189b27143b1" />


**1. Q defaults to QU**

The letter `q` is overwhelmingly followed by `u` in the languages considered. Instead of requiring two separate keystrokes for this frequent combination, the Q key produces `qu` directly.

A tap dance provides access to standalone `q` when needed, preserving compatibility with words and foreign terms that do not follow the usual pattern.

**2. COMBO T S -> C**

**3. Space-aware thumb bigram optimization**

When evaluating thumb usage, spaces must also be considered as part of the typing corpus.

Moving frequently used characters to thumb keys can introduce additional same-finger bigrams involving the space key. Examples include `c + space` and `é + space`, when both characters and the space key are assigned to the same thumb.

These sequences may increase SFB even when letter-to-letter bigram statistics look favorable.

One possible mitigation is a `ce` macro that outputs a space, allowing the user to avoid directly typing certain letter-space sequences with the same thumb.

This highlights an important consideration in thumb-based layouts: ergonomic evaluation should include character-to-space transitions, not just letter combinations.

### Design trade-offs

The two versions are evaluated across multiple languages and ergonomic metrics.

The 2T version is not intended to be universally superior in every metric. Changes in key placement can affect hand alternation, rolls, redirects, finger travel, and thumb activity differently depending on the language.

The goal is to understand these trade-offs and identify a configuration that performs well across the supported languages.

## LayerBench results

Despite being designed as a multilingual foundation, PolyGLoT achieves strong results in English, considering Effort and Same-Finger Bigrams (SFB).

Achieving strong results in both metrics simultaneously is noteworthy, especially considering that English is only one of the six languages considered in the project's design.

[PolyGLoT](https://layerbench.github.io/) / [PolyGLoT-2T](https://layerbench.github.io/analyze?corpus=en-general&layout=community%3Apolyglot-2t)

### Comparisons 

#### English

| Metric | **PolyGLoT** | QWERTY | Dvorak | Colemak-DH | Hands Down Neu | SNTH | Sturdy |
|---|---:|---:|---:|---:|---:|---:|---:|
| Effort ↓ | **416.33** | 1245.37 | 764.03 | 522.87 | 534.32 | 443.39 | 567.22 |
| SFB ↓ | **0.51%** | 5.41% | 2.19% | 1.13% | 0.96% | 0.49% | 0.78% |
| SFS ↓ | **5.69%** | 10.39% | 7.04% | 8.61% | 8.45% | 5.15% | 6.33% |
| LSB ↓ | **0.36%** | 7.13% | 1.41% | 1.95% | 2.04% | 0.76% | 2.19% |
| FSB ↓ | **0.17%** | 0.88% | 0.09% | 0.22% | 0.63% | 0.18% | 0.14% |
| Inward Rolls ↑ | **24.53%** | 20.28% | 23.93% | 25.87% | 32.28% | 29.81% | 23.44% |
| Outward Rolls ↑ | **20.99%** | 17.25% | 15.46% | 21.10% | 10.93% | 15.72% | 24.50% |
| Redirects ↓ | **3.14%** | 13.24% | 3.04% | 10.51% | 2.59% | 4.50% | 5.42% |
| Pinky Off Home ↓ | **3.96%** | 2.38% | 4.59% | 0.24% | 3.17% | 4.79% | 2.47% |
| Hand Balance ↓ | **14.45%** | 14.88% | 10.15% | 4.24% | 5.24% | 3.31% | 10.71% |

#### Portuguese

| Metric | **PolyGLoT** | Romak | Magic Romak |
|---|---:|---:|---:|
| Effort ↓ | **432.84** | 410.52 | 344.67 |
| SFB ↓ | **0.55%** | 1.65% | 1.70% |
| SFS ↓ | **6.56%** | 7.85% | 7.52% |
| LSB ↓ | **0.29%** | 0.75% | 0.00% |
| FSB ↓ | **0.10%** | 0.16% | 0.14% |
| Inward Rolls ↑ | **22.61%** | 25.75% | 26.20% |
| Outward Rolls ↑ | **12.97%** | 17.63% | 17.40% |
| Redirects ↓ | **2.94%** | 10.16% | 10.88% |
| Pinky Off Home ↓ | **5.84%** | 0.07% | 0.00% |
| Hand Balance ↓ | **10.06%** | 19.66% | 19.26% |

#### Spanish

| Metric | **PolyGLoT** | T-34 | Hands Down Gold |
|---|---:|---:|---:|
| Effort ↓ | **418.70** | 613.31 | 429.81 |
| SFB ↓ | **0.52%** | 0.50% | 2.41% |
| SFS ↓ | **6.28%** | 7.71% | 9.40% |
| LSB ↓ | **0.12%** | 2.43% | 0.95% |
| FSB ↓ | **0.14%** | 0.01% | 0.54% |
| Inward Rolls ↑ | **20.71%** | 28.09% | 19.80% |
| Outward Rolls ↑ | **12.28%** | 15.52% | 10.66% |
| Redirects ↓ | **2.49%** | 9.28% | 2.66% |
| Pinky Off Home ↓ | **5.69%** | 2.95% | 0.70% |
| Hand Balance ↓ | **15.46%** | 8.13% | 3.52% |

#### French

| Metric | **PolyGLoT** | BÉPO |
|---|---:|---:|
| Effort ↓ | **467.90** | 552.08 |
| SFB ↓ | **0.90%** | 1.79% |
| SFS ↓ | **4.76%** | 7.38% |
| LSB ↓ | **0.28%** | 0.80% |
| FSB ↓ | **0.12%** | 0.12% |
| Inward Rolls ↑ | **25.39%** | 25.23% |
| Outward Rolls ↑ | **20.54%** | 16.61% |
| Redirects ↓ | **3.52%** | 3.66% |
| Pinky Off Home ↓ | **5.92%** | 3.19% |
| Hand Balance ↓ | **23.40%** | 1.55% |

#### German

| Metric | **PolyGLoT** | QWERTY | Neo 2 |
|---|---:|---:|---:|
| Effort ↓ | **474.56** | 1269.02 | 565.49 |
| SFB ↓ | **1.00%** | 7.50% | 3.37% |
| SFS ↓ | **5.39%** | 11.65% | 6.26% |
| LSB ↓ | **0.43%** | 9.84% | 1.89% |
| FSB ↓ | **0.05%** | 0.39% | 0.22% |
| Inward Rolls ↑ | **21.95%** | 18.27% | 16.46% |
| Outward Rolls ↑ | **16.84%** | 17.38% | 27.24% |
| Redirects ↓ | **5.09%** | 12.77% | 5.15% |
| Pinky Off Home ↓ | **3.92%** | 2.24% | 4.80% |
| Hand Balance ↓ | **25.98%** | 20.62% | 3.60% |

#### Italian

| Metric | **PolyGLoT** | QWERTY | Hands Down Vibranium |
|---|---:|---:|---:|
| Effort ↓ | **399.95** | 1098.64 | 441.01 |
| SFB ↓ | **1.11%** | 6.17% | 1.23% |
| SFS ↓ | **4.96%** | 9.16% | 7.47% |
| LSB ↓ | **0.18%** | 5.37% | 0.71% |
| FSB ↓ | **0.08%** | 0.66% | 0.65% |
| Inward Rolls ↑ | **20.42%** | 18.47% | 27.26% |
| Outward Rolls ↑ | **14.32%** | 17.19% | 7.87% |
| Redirects ↓ | **2.05%** | 13.42% | 0.75% |
| Pinky Off Home ↓ | **5.92%** | 4.30% | 2.61% |
| Hand Balance ↓ | **12.92%** | 9.43% | 6.99% |


## Design philosophy

The goal is not to maximize a single metric for one language, but to establish a strong ergonomic baseline that works reasonably well across different languages.

PolyGLoT prioritizes a balanced combination of:

- **Low same-finger usage:** Minimize same-finger bigrams (SFB) and repetitive finger movements.
- **Hand alternation:** Encourage efficient alternation between hands.
- **Inward rolls:** Favor comfortable inward rolls where possible.
- **Fewer outward rolls:** Reduce less desirable outward movements.
- **Fewer redirects:** Minimize awkward directional changes between consecutive keystrokes.
- **Balanced finger distribution:** Avoid concentrating excessive workload on individual fingers.
- **Thumb utilization:** Make effective use of thumb keys to expand the available comfortable positions for frequently interacting characters. Moving E to the thumb frees a finger position for another vowel, allowing better vowel distribution and potentially reducing same-finger bigrams across languages. This is particularly relevant to Romance languages, where vowel combinations place additional demands on vowel distribution. However, thumb usage must remain balanced to avoid excessive thumb workload and repetitive activations.

## Language-specific variants

An important direction for PolyGLoT is the development of a common standard for language-specific branches (mini-variants).

Rather than creating completely independent layouts for each language, the idea is to preserve PolyGLoT's core architecture and ergonomic principles while allowing targeted adaptations based on individual language characteristics.

For example:

- **French:** Prioritize frequently used accented characters and language-specific typing patterns.
- **German:** Accommodate characters such as ä, ö, ü, and ß.
- **Portuguese and Spanish:** Optimize access to their accented characters and punctuation.

Adaptations could go beyond character placement, allowing individual variants to optimize key distribution, rolls, redirects, and other typing patterns according to their respective language corpora.

The goal is to make specialized layouts easier to develop while retaining a familiar ergonomic foundation and consistent underlying architecture.

## Project direction

Current and potential areas of development include:

- Refining both multilingual layout versions.
- Comparing the ergonomic trade-offs of different thumb arrangements.
- Improving accented-character mappings.
- Establishing guidelines for language-specific variants.
- Exploring language-specific optimization without compromising the core architecture.
- Evaluating additional languages and typing corpora.
- Comparing ergonomic metrics across different analyzers.

## Feedback and contributions

PolyGLoT is an ongoing experiment. Feedback, alternative arrangements, benchmark experiments, and ideas for language-specific variants are welcome.

Feel free to open an issue or submit a pull request.


## References
https://layerbench.github.io/
