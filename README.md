# PolyGLoT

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
<img width="1189" height="462" alt="image" src="https://github.com/user-attachments/assets/630db146-666a-4f42-8c37-a2380c16676d" />


### PolyGLoT 2T — Two-Thumb
<img width="1206" height="455" alt="image" src="https://github.com/user-attachments/assets/06de95a8-b1e5-4bd1-89a0-bb2b950cedd5" />
The 2T version explores a more extensive use of both thumbs, moving some frequently used characters away from the regular finger columns.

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

[PolyGLoT on LayerBench](https://layerbench.github.io/)

### Comparisons

- QWERTY: English
- Dvorak: English
- Colemak-DH
- Hands Down Neu
- SNTH: English
- Magic Romak: English

## Design philosophy

PolyGLoT prioritizes a balanced combination of:

- **Low same-finger usage:** Minimize same-finger bigrams (SFB) and repetitive finger movements.
- **Hand alternation:** Encourage efficient alternation between hands.
- **Inward rolls:** Favor comfortable inward rolls where possible.
- **Fewer outward rolls:** Reduce less desirable outward movements.
- **Fewer redirects:** Minimize awkward directional changes between consecutive keystrokes.
- **Balanced finger distribution:** Avoid concentrating excessive workload on individual fingers.
- **Thumb utilization:** Make effective use of thumb keys without introducing excessive thumb repetition.

The goal is not to maximize a single metric for one language, but to establish a strong ergonomic baseline that works reasonably well across different languages.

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
