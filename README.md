# Polyglot

**A multilingual thumb-alpha keyboard layout for English and Romance languages.**

Polyglot is an experimental ergonomic keyboard layout designed for multilingual typing. Its main goal is to balance typing efficiency, finger travel and uncomfortable finger movements across several languages, rather than optimizing exclusively for English.

The layout has been evaluated in English, Portuguese, Spanish, Italian and French using the [Cyanophage Keyboard Layout Analyzer](https://cyanophage.github.io/).

## Layout
<img width="607" height="197" alt="image" src="https://github.com/user-attachments/assets/41c75a3e-1cb0-47f8-b0fa-682f4c5c23ad" />

- **Right thumb:** E
- **Left thumb:** Space
- Designed for split, column-staggered and ortholinear keyboards with a thumb cluster.
- Language-specific characters and punctuation can be adapted to the user's needs.

[Try Polyglot in Cyanophage](https://cyanophage.github.io/playground.html?layout=fcmrjxpu%27q%3Bdsthvkniao%2Fzgwl%3D-by%2C.%5Ce&thumb=r&mode=ergo&lan=english)

## Background

Polyglot started as a modification of **DSTHK**, a thumb-alpha layout listed in Cyanophage. I liked its overall architecture and low finger travel, but found E on the left thumb difficult to adapt to.

Moving E to the right thumb and rearranging parts of the alpha block led to a different set of trade-offs, particularly lower redirects, lateral stretches and scissors. The layout then evolved towards a broader multilingual design, with an initial focus on English, Portuguese and Spanish, followed by Italian and French.

Other multilingual projects, such as [Romak](https://github.com/rafaelromao/romak), which targets Portuguese and English, provide useful context for exploring this design space.

## Design goals

- Maintain good performance across multiple languages.
- Keep Total Word Effort (TWE) and finger travel low.
- Minimize scissors, lateral stretches and same-finger bigrams.
- Reduce redirects without excessively sacrificing inward rolls.
- Make effective use of the thumb cluster while keeping the main alpha block familiar within the layout's own architecture.

## Statistics

The following results are from Cyanophage in Ergo mode. DSTHK's English results are included as a reference for the layout's original design. The remaining columns represent Polyglot evaluated with each language corpus.

| Metric | DSTHK (EN) | EN | PT | ES | IT | FR |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Total Word Effort | 740 | 768 | 860 | 777 | 797 | 892 |
| Finger Distance | 168 | 167 | 162 | 158 | 154 | 185 |
| Same Finger Bigram | 0.87% | 0.78% | 0.82% | 0.60% | 0.62% | 1.46% |
| Skip Bigram | 3.48% | 3.33% | 2.75% | 2.25% | 2.29% | 2.11% |
| Lateral Stretch | 0.42% | 0.22% | 0.11% | 0.08% | 0.02% | 0.23% |
| Scissors | 0.43% | 0.32% | 0.17% | 0.15% | 0.12% | 0.04% |
| Bigram Roll In | 33.39% | 28.61% | 18.52% | 20.80% | 18.49% | 26.49% |
| Bigram Roll Out | 14.61% | 15.67% | 18.52% | 17.64% | 16.84% | 16.07% |
| Redirects | 6.43% | 3.25% | 2.99% | 4.00% | 3.71% | 4.32% |
| Alternation | 20.10% | 33.43% | 44.48% | 44.00% | 38.34% | 32.66% |

EN = English · PT = Portuguese · ES = Spanish · IT = Italian · FR = French

### Highlights

- TWE below 900 across all five tested languages.
- SFB below 0.85% in four of the five languages, including 0.60% in Spanish and 0.62% in Italian.
- Skip bigrams below 2.8% in all four tested Romance languages.
- Lateral stretches below 0.25% across all five languages, reaching 0.02% in Italian.
- Scissors below 0.20% in all four tested Romance languages, reaching 0.04% in French.
- Compared with the reported DSTHK English results, Polyglot has approximately 49% fewer redirects and 48% fewer lateral stretches, at the cost of a 3.8% higher TWE and fewer inward rolls.

### Reproducing the results

During testing, I noticed that Cyanophage could report a different TWE on the initial page load than after selecting the same language again. When reproducing these results, reselect the desired corpus after opening the layout and allow the statistics to recalculate. Use the same geometry, corpus and effort settings when comparing layouts.

These are analyzer estimates, not direct measurements of typing speed, muscular effort or comfort. Language-specific characters and their placement can also affect the results.

## Trade-offs and future work

Polyglot is still a work in progress. Areas worth investigating include:

- Improving inward rolls in Portuguese, Spanish and Italian without increasing redirects or awkward movements.
- Reducing French SFB, currently the highest among the tested languages.
- Improving finger-load and hand-distance distribution, including thumb usage.
- Exploring consistent ways to handle accented characters and language-specific punctuation on a practical keymap.
- Benchmarking against other thumb-alpha and multilingual layouts, including DSTHK, Serotonin, Enthium, Hands Down variants and Romak.
- Evaluating additional Romance languages, such as Catalan, Galician and Romanian.
- Validating the layout through real-world typing, rather than relying solely on analyzer scores.

## Feedback and contributions

Polyglot is intended to be an open experiment. Feedback, alternative arrangements, benchmark results and practical typing experiences are welcome.

In particular, I'm interested in how other multilingual typists would balance inward rolls, redirects, SFB and uncomfortable finger movements, and whether the same core alpha arrangement can generalize to other languages.

Feel free to open an issue or submit a pull request with suggestions, improvements or experimental variants. When sharing benchmark results, please include the analyzer, corpus and relevant settings so that the results can be interpreted and reproduced.

## References and discussion

- [Cyanophage Keyboard Layout Analyzer](https://cyanophage.github.io/)
- [Cyanophage Layout Statistics — including DSTHK](https://cyanophage.github.io/table)
- [Romak — Portuguese and English keyboard layout](https://github.com/rafaelromao/romak)
- [Polyglot discussion on r/KeyboardLayouts](https://www.reddit.com/r/KeyboardLayouts/comments/1ycsx60/polyglot_a_multilingual_thumbalpha_keyboard/)
