# PolyGLoT keyboard layout

A multilingual ergonomic thumb-alpha keyboard layout designed as a foundation for language-specific optimization.

PolyGLoT is an experimental keyboard layout designed to establish a balanced ergonomic foundation across multiple languages, while maintaining a consistent architecture that can be further optimized for individual languages.

Its current scope includes English, Portuguese, Spanish, French, Italian, and German.

Its design focuses on:
- Low same-finger usage (max 1.1%)
- Efficient hand alternation. (min 37%)
- reduced redirects (max 5%)
- Low pinky usage (max pinky off home 2.8%)
  
Base Layer
<img width="1387" height="625" alt="image" src="https://github.com/user-attachments/assets/79881510-7450-49a3-8734-ebb541de3269" />

Accents
<img width="1387" height="625" alt="image" src="https://github.com/user-attachments/assets/c46e6b89-e0e1-493d-b2ce-df666e344ef4" />


```
simplified base version for cyanophage
p g l m j  x y o u q
n s r t v  k h a i c
z b w d =  - f / , .
        |  e
```

## Layout traits

- **Multilingual architecture:** A shared base layout designed for English, Portuguese, Spanish, French, Italian, and German.

- **Thumb-alpha:** The letter `E` is assigned to the right thumb, freeing a regular finger position and allowing a more flexible vowel distribution.

- **QU optimization:** The `Q` key produces `qu` by default, with standalone `q` accessible through tap dance.

- **C combo:** The letter `C` is accessed through the `S + T` combo, freeing a dedicated key position.

- **Punctuation combo:** Pressing `,` and `.` together produces `;`, reducing the need for dedicated punctuation keys.

- **Flexible Shift access:** Shift can be accessed by holding Space or through home-row modifiers, depending on personal preference and keyboard configuration.

- **Symmetrical modifiers:** Common modifiers are distributed across both hands, allowing modifier shortcuts without requiring dedicated outer-column keys. One exception is the Shift which is easily accessed by holding space. 

  | Modifier | Left hand | Right hand |
  |---|---|---|
  | Ctrl | V | K |
  | Alt | M | Y |
  | Super | J | X |

- **Modular accent layers:** Language-specific characters are organized into dedicated accent layers, preserving a consistent base layout across languages.

- **Language-specific extensibility:** The shared architecture provides a foundation for developing specialized variants without requiring users to learn an entirely different layout.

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
<img width="1360" height="522" alt="image" src="https://github.com/user-attachments/assets/11fe3254-1bb7-4652-ab93-99803ace8144" />

<!-- | Metric | PolyGLoT | QWERTY | Dvorak | Colemak-DH | Hands Down Neu | SNTH | Sturdy | Anymak:END |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Effort ↓ | 70.74 | 123.57 | 92.01 | 76.00 | 85.34 | 89.12 | 83.17 | 82.47 |
| SFB ↓ | 0.62% | 5.41% | 2.19% | 1.13% | 0.96% | 0.49% | 0.78% | 1.39% |
| SFS ↓ | 5.70% | 10.39% | 7.04% | 8.61% | 8.45% | 5.15% | 6.33% | 9.18% |
| LSB ↓ | 2.01% | 7.13% | 1.41% | 1.95% | 2.04% | 0.76% | 2.19% | 1.63% |
| FSB ↓ | 0.18% | 0.88% | 0.09% | 0.22% | 0.63% | 0.18% | 0.14% | 0.14% |
| Inward Rolls ↑ | 23.13% | 20.28% | 23.93% | 25.87% | 32.28% | 29.81% | 23.44% | 28.57% |
| Outward Rolls ↑ | 22.17% | 17.25% | 15.46% | 21.10% | 10.93% | 15.72% | 24.50% | 14.04% |
| Redirects ↓ | 2.91% | 13.24% | 3.04% | 10.51% | 2.59% | 4.50% | 5.42% | 2.58% |
| Pinky Off Home ↓ | 1.73% | 2.38% | 4.59% | 0.24% | 3.17% | 4.79% | 2.47% | 2.39% |
| Hand Balance ↓ | 9.99% | 14.88% | 10.15% | 4.24% | 5.24% | 3.31% | 10.71% | 5.26% | -->

#### Portuguese

<!-- | Metric | PolyGLoT | Romak | Magic Romak | Anymak:END |
| --- | --- | --- | --- | --- |
| Effort ↓ | 75.48 | 77.12 | 75.29 | 105.73 |
| SFB ↓ | 0.39% | 1.65% | 1.70% | 1.61% |
| SFS ↓ | 7.82% | 7.85% | 7.52% | 9.29% |
| LSB ↓ | 0.92% | 0.75% | 0.00% | 2.26% |
| FSB ↓ | 0.10% | 0.16% | 0.14% | 0.10% |
| Inward Rolls ↑ | 21.85% | 25.75% | 26.20% | 20.62% |
| Outward Rolls ↑ | 16.47% | 17.63% | 17.40% | 11.96% |
| Redirects ↓ | 2.89% | 10.16% | 10.88% | 2.81% |
| Pinky Off Home ↓ | 2.70% | 0.07% | 0.00% | 3.69% |
| Hand Balance ↓ | 2.58% | 19.66% | 19.26% | 3.24% | -->
<img width="1360" height="522" alt="image" src="https://github.com/user-attachments/assets/fae97eb0-7e8e-49eb-8699-acbd52201b79" />


#### Spanish

<!-- | Metric | PolyGLoT | T-34 | Hands Down Gold | Anymak:END |
| --- | --- | --- | --- | --- |
| Effort ↓ | 74.45 | 87.07 | 73.63 | 94.58 |
| SFB ↓ | 0.23% | 0.50% | 1.95% | 1.42% |
| SFS ↓ | 7.38% | 7.64% | 8.18% | 9.36% |
| LSB ↓ | 0.50% | 2.43% | 0.95% | 1.82% |
| FSB ↓ | 0.14% | 0.01% | 0.54% | 0.08% |
| Inward Rolls ↑ | 21.75% | 28.10% | 19.80% | 17.59% |
| Outward Rolls ↑ | 14.03% | 15.52% | 10.66% | 15.18% |
| Redirects ↓ | 3.55% | 9.29% | 2.66% | 2.70% |
| Pinky Off Home ↓ | 2.68% | 2.95% | 0.70% | 2.03% |
| Hand Balance ↓ | 8.45% | 8.14% | 3.52% | 0.30% | -->
<img width="1360" height="522" alt="image" src="https://github.com/user-attachments/assets/53bb773b-5630-46ba-bdec-6918e944b4c2" />

#### French

<!-- | Metric | PolyGLoT | BÉPO | Anymak:END |
| --- | --- | --- | --- |
| Effort ↓ | 73.87 | 96.32 | 102.85 |
| SFB ↓ | 0.50% | 1.79% | 1.94% |
| SFS ↓ | 4.14.% | 7.38% | 8.50% |
| LSB ↓ | 0.80% | 0.80% | 1.62% |
| FSB ↓ | 0.10% | 0.12% | 0.32% |
| Inward Rolls ↑ | 22.86% | 25.23% | 22.18% |
| Outward Rolls ↑ | 24.71% | 16.61% | 15.35% |
| Redirects ↓ | 3.53% | 3.66% | 3.81% |
| Pinky Off Home ↓ | 2.86% | 3.19% | 2.89% |
| Hand Balance ↓ | 11.59% | 1.55% | 2.34% | -->
<img width="1360" height="512" alt="image" src="https://github.com/user-attachments/assets/2de0b78d-85fb-4e4c-88d7-629f34dcc550" />


#### German

<!-- | Metric | PolyGLoT | QWERTY | Neo 2 | Anymak:END |
| --- | --- | --- | --- | --- |
| Effort ↓ | 73.08 | 126.44 | 122.57 | 87.47 |
| SFB ↓ | 1.05% | 7.50% | 3.38% | 1.43% |
| SFS ↓ | 5.33% | 11.65% | 6.33% | 6.70% |
| LSB ↓ | 1.24% | 9.84% | 1.90% | 1.25% |
| FSB ↓ | 0.05% | 0.39% | 0.22% | 0.31% |
| Inward Rolls ↑ | 22.16% | 18.27% | 16.40% | 30.37% |
| Outward Rolls ↑ | 15.72% | 17.38% | 27.15% | 13.54% |
| Redirects ↓ | 4.70% | 12.77% | 5.13% | 4.27% |
| Pinky Off Home ↓ | 2.73% | 2.24% | 5.06% | 1.99% |
| Hand Balance ↓ | 24.98% | 20.62% | 3.86% | 5.84% | -->
<img width="1360" height="512" alt="image" src="https://github.com/user-attachments/assets/48b28541-ad95-4794-b1f8-08c1d2810941" />



#### Italian
<!-- 
| Metric | PolyGLoT | QWERTY | Hands Down Vibranium | Anymak:END |
| --- | --- | --- | --- | --- |
| Effort ↓ | 72.48 | 128.47 | 74.74 | 81.39 |
| SFB ↓ | 0.64% | 6.17% | 1.07% | 1.83% |
| SFS ↓ | 6.78% | 9.16% | 7.04% | 8.67% |
| LSB ↓ | 0.71% | 5.37% | 0.71% | 1.26% |
| FSB ↓ | 0.08% | 0.66% | 0.65% | 0.13% |
| Inward Rolls ↑ | 24.81% | 18.47% | 27.26% | 18.42% |
| Outward Rolls ↑ | 12.13% | 17.19% | 7.87% | 13.90% |
| Redirects ↓ | 2.66% | 13.42% | 0.75% | 3.06% |
| Pinky Off Home ↓ | 2.70% | 4.30% | 2.61% | 2.15% |
| Hand Balance ↓ | 4.82% | 9.43% | 6.99% | 0.77% | -->
<img width="1360" height="512" alt="image" src="https://github.com/user-attachments/assets/ae8cc6f4-428d-4e74-a050-f723c71d7e49" />


### SFB results including space and shift
<img width="584" height="432" alt="chart-bar" src="https://github.com/user-attachments/assets/a71e73e1-36ee-4156-9eb4-f108be8b0c7a" />

When Space and Shift are enabled, PolyGLoT's SFB remains below 1% in all six languages: English 0.59%, Portuguese 0.37%, Spanish 0.22%, French 0.44%, German 0.97%, and Italian 0.60%.

## Design philosophy

The goal is not to maximize a single metric for one language, but to establish a strong ergonomic baseline that works reasonably well across different languages.

PolyGLoT prioritizes a balanced combination of:

- **Low same-finger usage:** Minimize same-finger bigrams (SFB) and repetitive finger movements.
- **Hand alternation:** Encourage efficient alternation between hands.
- **Inward rolls:** Favor comfortable inward rolls where possible.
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
