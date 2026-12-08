# PolyGLoT 

**A multilingual ergonomic thumb-alpha keyboard layout designed as a foundation for language-specific optimization.**

PolyGLoT is an experimental keyboard layout designed to establish a balanced ergonomic foundation across multiple languages, while maintaining a consistent architecture that can be further optimized for individual languages. 
<img width="779" height="442" alt="Screenshot From 2026-12-08 11-06-29" src="https://github.com/user-attachments/assets/c2402944-1ad8-4adf-92c3-42b6f14191a4" />
<img width="779" height="442" alt="Screenshot From 2026-12-08 11-06-33" src="https://github.com/user-attachments/assets/019b342f-15dd-4f67-a32c-801d3e20e731" />
<img width="779" height="442" alt="Screenshot From 2026-12-08 11-06-34" src="https://github.com/user-attachments/assets/2d43ad77-7e75-4137-8143-4b5772309255" />
<img width="779" height="442" alt="Screenshot From 2026-12-08 11-06-37" src="https://github.com/user-attachments/assets/86f264a0-9494-4af8-ae6a-42581ceeec89" />



Currently, its scope includes English, Portuguese, Spanish, French, Italian, and German.

## LayerBench results

Despite being designed as a multilingual foundation, Polyglot achieves expressive results in English, considering Effort and Same-Finger Bigrams (SFB).

Achieving strong results in both metrics simultaneously is noteworthy, especially considering that English is only one of the six languages considered in the project's design.

[**PolyGLoT on LayerBench**](https://layerbench.github.io/analyze?corpus=en-general&layout=community%3Apolyglot)

### Comparisons
**qwerty: en**
<img width="1440" height="827" alt="Screenshot From 2026-12-08 11-07-08" src="https://github.com/user-attachments/assets/008aa871-3b82-434c-808f-0c77d46727be" />

**Dvorak: en**
<img width="1440" height="827" alt="Screenshot From 2026-12-08 11-08-28" src="https://github.com/user-attachments/assets/49c95060-6b39-4e6e-afc2-eb01879e4c19" />

**Colemak-DH**
<img width="1440" height="827" alt="Screenshot From 2026-12-08 11-08-33" src="https://github.com/user-attachments/assets/752d671b-9013-4941-bec9-7dab09165d5f" />

**Hands Down Neu**
<img width="1440" height="827" alt="Screenshot From 2026-12-08 11-07-22" src="https://github.com/user-attachments/assets/18fbe7d4-544c-4c0b-a7b9-e163e571b8cc" />

**SNTH: en**
<img width="1440" height="827" alt="Screenshot From 2026-12-08 11-09-06" src="https://github.com/user-attachments/assets/ca58b94c-7e14-4bf4-bbf9-359e60b98055" />

**Magic Romak: en**
<img width="1440" height="827" alt="Screenshot From 2026-12-08 11-08-14" src="https://github.com/user-attachments/assets/046cfb79-b8ff-4ece-9642-9deb2bd62cf6" />



## Design philosophy

PolyGLoT prioritizes a balanced combination of:

- **Low same-finger usage:** Minimize same-finger bigrams (SFB) and repetitive finger movements.
- **Hand alternation:** Encourage efficient alternation between hands.
- **Inward rolls:** Favor comfortable inward rolls where possible.
- **Fewer outward rolls:** Reduce less desirable outward movements.
- **Fewer redirects:** Minimize awkward directional changes between consecutive keystrokes.
- **Balanced finger distribution:** Avoid concentrating excessive workload on individual fingers.

The goal is not to maximize a single metric for one language, but to establish a strong ergonomic baseline that works reasonably well across different languages.

## Language-specific variants

An important direction for Polyglot is the development of a common standard for language-specific branches (mini-variants).

Rather than creating completely independent layouts for each language, the idea is to preserve PolyGLoT's core architecture and ergonomic principles while allowing targeted adaptations based on individual language characteristics.

For example:

- **French:** Prioritize frequently used accented characters and language-specific typing patterns.
- **German:** Accommodate characters such as ä, ö, ü, and ß.
- **Portuguese and Spanish:** Optimize access to their accented characters and punctuation.

Adaptations could go beyond character placement, allowing individual variants to optimize key distribution, rolls, redirects, and other typing patterns according to their respective language corpora.

The goal is to make specialized layouts easier to develop while retaining a familiar ergonomic foundation and consistent underlying architecture.

## Project direction

Current and potential areas of development include:

- Refining the multilingual base layout.
- Improving accented-character mappings.
- Establishing guidelines for language-specific variants.
- Exploring language-specific optimization without compromising the core architecture.
- Evaluating additional languages and typing corpora.
- Comparing ergonomic metrics across different analyzers.

## Feedback and contributions

PolyGLoT is an ongoing experiment. Feedback, alternative arrangements, benchmark experiments, and ideas for language-specific variants are welcome.

Feel free to open an issue or submit a pull request.
