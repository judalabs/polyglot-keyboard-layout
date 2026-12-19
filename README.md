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
## Layout traits

- **Multilingual architecture:** A shared base layout designed for English, Portuguese, Spanish, French, Italian, and German.

- **Thumb-alpha:** The letter `E` is assigned to the right thumb, freeing a regular finger position and allowing a more flexible vowel distribution.

- **QU optimization:** The `Q` key produces `qu` by default, with standalone `q` accessible through tap dance.

- **C combo:** The letter `C` is accessed through the `S + T` combo, freeing a dedicated key position.

- **Punctuation combo:** Pressing `,` and `.` together produces `;`, reducing the need for dedicated punctuation keys.

- **Flexible Shift access:** Shift can be accessed by holding Space or through home-row modifiers, depending on personal preference and keyboard configuration.

- **Symmetrical modifiers:** Common modifiers are distributed across both hands, allowing modifier shortcuts without requiring dedicated outer-column keys.

  | Modifier | Left hand | Right hand |
  |---|---|---|
  | Ctrl | V | K |
  | Alt | M | Y |
  | Super | J | X |
  | Shift | T | H |

- **Modular accent layers:** Language-specific characters are organized into dedicated accent layers, preserving a consistent base layout across languages.

- **Language-specific extensibility:** The shared architecture provides a foundation for developing specialized variants without requiring users to learn an entirely different layout.

### Language-specific adaptations

One possible optimization for Italian, French, and German is swapping the positions of `Z` and `B`.

This adjustment moves `Z` from the pinky to the ring finger, potentially improving finger workload distribution and typing comfort depending on the language.

Such minor adaptations can be introduced without significantly changing the core layout or compromising existing muscle memory. Their benefits should be evaluated individually using the corresponding language corpus.

## Trade-offs and limitations

PolyGLoT introduces compromises in pursuit of multilingual ergonomic performance.

### Learning curve

Moving `E`, one of the most frequently used letters across the supported languages, to the thumb cluster represents a significant departure from conventional keyboard layouts.

Users who are unfamiliar with thumb-alpha layouts may require a longer adaptation period to develop the necessary muscle memory.

### Combo-dependent letter access

The letter `C` does not have a dedicated key and is accessed through a combo instead.

Although this frees a valuable key position, it introduces an additional coordination requirement that may affect typing fluency, particularly during the learning period.

### Hand balance

Although PolyGLoT achieves low same-finger bigrams and competitive effort scores, an even distribution of workload between both hands has not been achieved across all languages.

German, in particular, presents a finger-key workload imbalance of approximately 26 percentage points, with around 63% of usage on the left hand and 37% on the right, excluding thumbs and spaces.

This imbalance remains an opportunity for further optimization, especially through language-specific variants.

## LayerBench results


Despite being designed as a multilingual foundation rather than being optimized for a single language, PolyGLoT achieves competitive results across all six supported languages, particularly in effort, same-finger bigrams, lateral stretches, and redirects.

Its ergonomic performance also remains competitive when spaces and Shift activations are included in the analysis, providing a more representative view of everyday typing.

The goal is not to maximize a single metric, but to achieve consistently good results across multiple languages while maintaining a shared ergonomic architecture.


[PolyGLoT](https://layerbench.github.io/analyze?corpus=en-general&layout=community%3Apolyglot)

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
