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

## Layout versions

PolyGLoT has two main layout versions, exploring different ways to distribute workload between the fingers and thumbs.

### PolyGLoT — Original
The original version establishes the multilingual ergonomic baseline.
Base Layer
<img width="1189" height="462" alt="image" src="https://github.com/user-attachments/assets/630db146-666a-4f42-8c37-a2380c16676d" />

Accents Part 1(Mainly Portuguese, Spanish and French) Accents 
<img width="1171" height="512" alt="image" src="https://github.com/user-attachments/assets/6ce7f434-9eaa-481f-b582-d086da44a6e1" />

Accents Part 2(Mainly French & German) Accents
<img width="1171" height="512" alt="image" src="https://github.com/user-attachments/assets/e94aa32e-ed63-4704-95fa-aaa8366f1170" />


### PolyGLoT 2T — Two-Thumb
The 2T version explores a more extensive use of both thumbs, moving some frequently used characters away from the regular finger columns. The only changed layer is the base.

<img width="1206" height="455" alt="image" src="https://github.com/user-attachments/assets/06de95a8-b1e5-4bd1-89a0-bb2b950cedd5" />

Its main changes are:

**1. Q defaults to QU**

The letter `q` is overwhelmingly followed by `u` in the languages considered. Instead of requiring two separate keystrokes for this frequent combination, the Q key produces `qu` directly.

A tap dance provides access to standalone `q` when needed, preserving compatibility with words and foreign terms that do not follow the usual pattern.

**2. C moved to a thumb key**

The letter `c` was moved to a thumb position to eliminate the main same-finger bigram identified in the previous arrangement.

This is particularly relevant because reducing repetitive same-finger movements is one of PolyGLoT's core ergonomic goals.

**3. Greater use of both thumbs**

The 2T arrangement makes more deliberate use of thumb keys to redistribute workload away from the regular fingers.

The goal is not simply to maximize thumb usage, but to find a better balance between thumb activity, finger movement, rolls, and same-finger sequences.

**4. Space-aware thumb bigram optimization**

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
| Metric | **PolyGLoT** | **PolyGLoT-2T** | QWERTY | Dvorak | Colemak-DH | Hands Down Neu | SNTH | Sturdy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Effort ↓ | **442.53** | **437.71** | 1245.37 | 764.03 | 522.87 | 534.32 | 443.39 | 567.22 |
| SFB ↓ | **0.61%** | **0.47%** | 5.41% | 2.19% | 1.13% | 0.96% | 0.49% | 0.78% |
| SFS ↓ | **5.35%** | **4.90%** | 10.39% | 7.04% | 8.61% | 8.45% | 5.15% | 6.33% |
| LSB ↓ | **0.36%** | **0.36%** | 7.13% | 1.41% | 1.95% | 2.04% | 0.76% | 2.19% |
| FSB ↓ | **0.13%** | **0.16%** | 0.88% | 0.09% | 0.22% | 0.63% | 0.18% | 0.14% |
| Inward Rolls ↑ | **25.63%** | **25.74%** | 20.28% | 23.93% | 25.87% | 32.28% | 29.81% | 23.44% |
| Outward Rolls ↑ | **20.96%** | **21.85%** | 17.25% | 15.46% | 21.10% | 10.93% | 15.72% | 24.50% |
| Redirects ↓ | **3.07%** | **3.37%** | 13.24% | 3.04% | 10.51% | 2.59% | 4.50% | 5.42% |
| Pinky Off Home ↓ | **4.38%** | **5.71%** | 2.38% | 4.59% | 0.24% | 3.17% | 4.79% | 2.47% |
| Hand Balance ↓ | **15.59%** | **11.43%** | 14.88% | 10.15% | 4.24% | 5.24% | 3.31% | 10.71% |

#### Portuguese
| Metric | **PolyGLoT** | **PolyGLoT-2T** | Romak | Magic Romak |
|---|---:|---:|---:|---:|
| Effort ↓ | **476.41** | **460.13** | 410.52 | 344.67 |
| SFB ↓ | **0.57%** | **0.55%** | 1.65% | 1.70% |
| SFS ↓ | **5.30%** | **4.81%** | 7.85% | 7.52% |
| LSB ↓ | **0.29%** | **0.29%** | 0.75% | 0.00% |
| FSB ↓ | **0.10%** | **0.10%** | 0.16% | 0.14% |
| Inward Rolls ↑ | **22.99%** | **23.21%** | 25.75% | 26.20% |
| Outward Rolls ↑ | **13.98%** | **14.35%** | 17.63% | 17.40% |
| Redirects ↓ | **3.29%** | **3.35%** | 10.16% | 10.88% |
| Pinky Off Home ↓ | **5.90%** | **6.90%** | 0.07% | 0.00% |
| Hand Balance ↓ | **8.54%** | **5.26%** | 19.66% | 19.26% |

#### Spanish
| Metric | **PolyGLoT** | **PolyGLoT-2T** | T-34 | Hands Down Gold |
|---|---:|---:|---:|---:|
| Effort ↓ | **475.64** | **453.76** | 613.31 | 429.81 |
| SFB ↓ | **0.54%** | **0.44%** | 0.50% | 2.41% |
| SFS ↓ | **5.14%** | **4.52%** | 7.71% | 9.40% |
| LSB ↓ | **0.12%** | **0.12%** | 2.43% | 0.95% |
| FSB ↓ | **0.16%** | **0.14%** | 0.01% | 0.54% |
| Inward Rolls ↑ | **22.23%** | **21.86%** | 28.09% | 19.80% |
| Outward Rolls ↑ | **12.47%** | **12.63%** | 15.52% | 10.66% |
| Redirects ↓ | **2.68%** | **2.88%** | 9.28% | 2.66% |
| Pinky Off Home ↓ | **6.96%** | **7.98%** | 2.95% | 0.70% |
| Hand Balance ↓ | **14.70%** | **10.90%** | 8.13% | 3.52% |

#### French
| Metric | **PolyGLoT** | **PolyGLoT-2T** | BÉPO |
|---|---:|---:|---:|
| Effort ↓ | **502.25** | **487.45** | 552.08 |
| SFB ↓ | **1.13%** | **0.87%** | 1.79% |
| SFS ↓ | **5.32%** | **4.52%** | 7.38% |
| LSB ↓ | **0.28%** | **0.28%** | 0.80% |
| FSB ↓ | **0.11%** | **0.12%** | 0.12% |
| Inward Rolls ↑ | **26.08%** | **26.35%** | 25.23% |
| Outward Rolls ↑ | **20.07%** | **21.28%** | 16.61% |
| Redirects ↓ | **4.20%** | **3.80%** | 3.66% |
| Pinky Off Home ↓ | **5.76%** | **7.14%** | 3.19% |
| Hand Balance ↓ | **23.35%** | **20.23%** | 1.55% |

#### German
| Metric | **PolyGLoT** | **PolyGLoT-2T** | QWERTY | Neo 2 |
|---|---:|---:|---:|---:|
| Effort ↓ | **499.70** | **492.21** | 1269.02 | 565.49 |
| SFB ↓ | **1.61%** | **0.86%** | 7.50% | 3.37% |
| SFS ↓ | **5.40%** | **5.09%** | 11.65% | 6.26% |
| LSB ↓ | **0.43%** | **0.43%** | 9.84% | 1.89% |
| FSB ↓ | **0.04%** | **0.04%** | 0.39% | 0.22% |
| Inward Rolls ↑ | **22.27%** | **25.75%** | 18.27% | 16.46% |
| Outward Rolls ↑ | **16.75%** | **18.26%** | 17.38% | 27.24% |
| Redirects ↓ | **4.67%** | **5.58%** | 12.77% | 5.15% |
| Pinky Off Home ↓ | **5.08%** | **5.17%** | 2.24% | 4.80% |
| Hand Balance ↓ | **24.95%** | **23.62%** | 20.62% | 3.60% |

#### Italian
| Metric | **PolyGLoT** | **PolyGLoT-2T** | QWERTY | Hands Down Vibranium |
|---|---:|---:|---:|---:|
| Effort ↓ | **439.56** | **419.89** | 1098.64 | 441.01 |
| SFB ↓ | **1.10%** | **0.90%** | 6.17% | 1.23% |
| SFS ↓ | **5.12%** | **4.19%** | 9.16% | 7.47% |
| LSB ↓ | **0.18%** | **0.18%** | 5.37% | 0.71% |
| FSB ↓ | **0.07%** | **0.08%** | 0.66% | 0.65% |
| Inward Rolls ↑ | **20.52%** | **21.60%** | 18.47% | 27.26% |
| Outward Rolls ↑ | **14.03%** | **15.05%** | 17.19% | 7.87% |
| Redirects ↓ | **3.73%** | **2.25%** | 13.42% | 0.75% |
| Pinky Off Home ↓ | **5.93%** | **6.15%** | 4.30% | 2.61% |
| Hand Balance ↓ | **11.37%** | **8.66%** | 9.43% | 6.99% |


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
