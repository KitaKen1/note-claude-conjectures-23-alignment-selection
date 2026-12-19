# [Note on Claude Conjectures #23] Were test sites held out before alignment selection?

- **Target source** — Anthropic, [*Some repeat proteins of Wolbachia and insects may recognize insect rRNA genes one base per repeat*](https://conjectures.claude.com/genome-gazing/23), version 1, 17 December 2026, and the accompanying [technical paper](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf) (Yoon et al., pp. 15, 40, and 51).
- **Focus of this report** — Whether the reported base-prediction scores (`58–70%` in the technical paper; `67%` and `58%` in the web report) measure accuracy on sites held out from the entire procedure.

In [*Claude Conjectures*, Genome Gazing #23](https://conjectures.claude.com/genome-gazing/23), Anthropic proposes that repeat-containing proteins in *Wolbachia* bacteria and insects recognize insect rRNA genes one DNA base per repeat. To evaluate that recognition code, the authors test how accurately a learned rule predicts DNA bases from protein repeats, reporting **58–70%** accuracy in the [technical paper](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf#page=16) (baseline **31%**) and **67%** or **58%** in the [web report](https://conjectures.claude.com/genome-gazing/23#b-ev-letters) (baselines **31%** and **33%**).

**This repository notes that the technical paper selected the repeat-to-DNA alignment using all sites, including the test sites later held out when fitting the prediction code.** The web report mentions selecting among 248 candidate alignments under a different split scheme, without stating whether test sites were excluded during that selection. The published scores therefore leave open how accurately the full procedure predicts bases at genuinely unseen sites.

| Analysis | Step 1: Choose alignment<br>*(which repeat faces which DNA position)* | Step 2: Fit the code<br>*(which repeat type predicts A, C, G, or T)* | Reported accuracy |
|---|---|---|---|
| **Technical paper** ([p. 15](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf#page=16), [p. 40](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf#page=41)) | **All sites** (includes test sites) | Training half only | **58–70%** (baseline 31%) |
| **Web report #23** ([Figs. 1b, 2](https://conjectures.claude.com/genome-gazing/23#b-ev-letters)) | **Not specified** (chosen from 248 candidates) | Training groups only | **67%** / **58%** (baseline 31% / 33%) |
| **Strict holdout** *(needed comparison)* | Training only | Training only | **Unknown** |

### Contributions

- **Contribution 1** — Connects the technical paper’s `58–70%` claim to its Methods statement that alignment selection used all sites, separating that confirmed fact from the open documentation question for the web report’s `67%` and `58%` scores and from the location-prediction hits in [Figure 4](https://conjectures.claude.com/genome-gazing/23#b-ev-forecasts).

## 1. Background and problem statement

### Background

Some proteins consist of a series of repeating units. In bacterial TAL effectors, a well-studied precedent, each repeat corresponds to a specific DNA base ([Moscou and Bogdanove, 2009](https://doi.org/10.1126/science.1178817)). Anthropic noticed a similar association between repeat proteins in *Wolbachia* (an intracellular bacterium of insects) and insects themselves, and distinctive base changes in insect rRNA genes. Treating those altered regions as candidate recognition sites, the team tested whether a repeat-to-base rule inferred from some sites predicts the DNA bases at others.

### Two distinct steps: alignment vs. code

Evaluating base prediction requires two sequential choices before scoring held-out sites:

```text
Step 1 (Alignment) : pair each protein repeat with a DNA position   (Repeat 1 ↔ Pos 1, Repeat 2 ↔ Pos 2, …)
Step 2 (Code)      : learn the lookup rule on training sites only   (Repeat type X → base A, C, G, or T)
Step 3 (Test)      : apply the learned code to held-out sites and count correct bases
```

- **Step 1 (Alignment)** determines *which repeat unit sits opposite which DNA position* near each candidate site. In the web report, this involves choosing among **248 candidate alignments**.
- **Step 2 (Code)** takes those fixed pairings and learns *which DNA letter each repeat type tends to match*.

### What the technical paper and web report say

- **Technical paper (confirmed):** Under *Inference of the Wolbachia repeat code*, the [Methods (p. 40)](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf#page=41) state that alignments were chosen “**using all sites, including those later held out**.” Only after fixing the alignment did the authors split the aligned regions in half, fitting the code on one half and scoring it on the other ([Supplementary Fig. 10d and h, p. 51](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf#page=52)). Across splits, accuracy ranged from **58–70%** against a **31%** majority-base baseline ([p. 15](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf#page=16)).
- **Web report (not specified):** [Figures 1b and 2](https://conjectures.claude.com/genome-gazing/23#b-ev-letters) evaluate groups held out in turn rather than half-splits, reporting **67%** vs. **31%** under an exploratory 11-group split by site and **58%** vs. **33%** under the primary grouping (holding out broader connected groups of related types did not beat the baseline). The text mentions **248 candidate alignments**, but does not specify whether alignment selection was repeated inside each training split or performed once using all sites.

### This repository’s observation: Step 1 matters even when Step 2 is held out

The alignment defines which repeat–base pairs enter the scoring table. If test sites help select the winning alignment, those sites can steer Step 1 toward a pairing that makes repeat types and DNA letters agree consistently across the full dataset—including on the test sites themselves. Holding test sites out only at Step 2 prevents the lookup table from peeking at them, but it does not undo the selection advantage already baked in at Step 1.

This is a standard form of upstream selection bias ([Appendix B](#appendix-b-related-work-on-validation)): performance estimated after selecting structure on the full dataset can appear higher than true out-of-sample accuracy even when the downstream rule is cross-validated. That does not establish the size of the effect in #23. If excluding test sites from Step 1 always selected the same alignment, the accuracy in #23 would not change at all. The published numbers simply do not distinguish between no change and a large drop.

## 2. How this observation changes the interpretation

| Aspect | Anthropic’s proposal (#23) | What this repository implies |
|---|---|---|
| **Base prediction** ([Technical paper, p. 15](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf#page=16)) | **58–70%** of bases predicted across half-splits (baseline **31%**). | Measures accuracy *given an alignment selected using all sites*. Accuracy when test sites are excluded from both steps remains unknown. |
| **Grouped cross-validation** ([Web Figs. 1b and 2](https://conjectures.claude.com/genome-gazing/23#b-ev-letters)) | **67%** vs. **31%** (11-group split) and **58%** vs. **33%** (primary grouping); mentions **248** candidate alignments. | Does not specify whether the choice among 248 alignments was repeated within each training split. The `9 pp` gap reflects different groupings, not alignment leakage. |
| **Location forecasting** ([Web Fig. 4](https://conjectures.claude.com/genome-gazing/23#b-ev-forecasts)) | Top-ranked position hit in **13 of 79** long-array predictions (`0/32` for shorter arrays). | Evaluates *location* prediction, not base accuracy. The Step 1 alignment concern alone does not invalidate these hits. |

Anthropic proposes that *Wolbachia* and insect repeat proteins recognize insect rRNA genes one base per repeat. The recognition hypothesis remains plausible, but the published base-accuracy figures cannot establish how well the full procedure generalizes to unseen sites until Step 1 and Step 2 are separated cleanly.

**What this affects**

- **Base-prediction scores (Technical paper p. 15; Web Figs. 1b and 2)** — State beside each figure whether test sites entered alignment selection. Where they did, reporting the score on the same splits with test sites excluded from both Step 1 and Step 2 (or noting if the selected alignment never changes) would settle how much the distinction matters.
- **Evidence beyond base accuracy (Web Fig. 4)** — The alignment-selection concern leaves the repeat–rRNA associations and the location-prediction hits (`13` vs. a maximum of `12` in 20,000 host-exchange controls) unchanged. Whether the proteins directly bind DNA remains open.
- **Independent recomputation** — The public [Data section](https://conjectures.claude.com/genome-gazing/23#dth) lists three accessions (`GCA_944319705.1`, `GCA_958431115.1`, `GCA_910592295.1`) from the 39-genome re-extraction sample and omits the full 935-genome list, split assignments, candidate alignment scores, and per-split predictions.

## AI disclosure

Kenta Kitamura ([KitaKen1](https://github.com/KitaKen1) on GitHub) prepared this report with assistance from a large language model (LLM).

## Appendix A. Feedback to Anthropic

*Submitted to Anthropic on 19 December 2026 regarding version 1 (17 December 2026).*

> About Claude Conjectures #23<br>
> Web report: https://conjectures.claude.com/genome-gazing/23#b-ev-letters<br>
> Technical paper: https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf
>
> The technical paper reports 58–70% accuracy for predicting bases (p. 15). According to the Methods (p. 40), the authors used all sites to select the alignment, then held out test sites when fitting the code.
>
> Evidence 1 of the web report mentions 248 candidate alignments. It is unclear whether the authors selected the alignment separately within each training split.
>
> It may be worth clarifying whether test sites influenced alignment selection for the 67% and 58% results. If so, reporting accuracy on the same splits with test sites excluded from both steps would show how much this choice matters.
>
> I’ve posted a more detailed explanation in the repository below.
>
> GitHub: https://github.com/KitaKen1/note-claude-conjectures-23-alignment-selection

## Appendix B. Related work on validation

- [Ambroise and McLachlan (2002)](https://pubmed.ncbi.nlm.nih.gov/11983868/) showed how selecting genes on the full dataset before cross-validating a classifier biases its estimated accuracy. Here the upstream selection concerns repeat–DNA pairings rather than genes.
- [Varma and Simon (2006)](https://pubmed.ncbi.nlm.nih.gov/16504092/) distinguish selecting a model from estimating the performance of the entire selection-and-fitting procedure.
- [Roberts et al. (2017)](https://doi.org/10.1111/ecog.02881) explain why structured or phylogenetically related observations require block holdouts. Holding out whole clades addresses relatedness, which is a separate issue from keeping test outcomes out of Step 1 selection.

## History of this repository

- **19 December 2026** — Published this note on GitHub ([Wayback Machine snapshot of this repository](https://web.archive.org/web/20261219110835/https://github.com/KitaKen1/note-claude-conjectures-23-alignment-selection)).
- **19 December 2026** — Archived version 1 of Anthropic’s [Genome Gazing #23](https://conjectures.claude.com/genome-gazing/23) to preserve the description of alignment selection and the reported base-prediction scores in Evidence 1 ([Wayback Machine snapshot of the original report](https://web.archive.org/web/20261219110854/https://conjectures.claude.com/genome-gazing/23)).
- **19 December 2026** — Published a [short explanation on Medium](https://medium.com/@kitamura.kenta.1988/a-short-note-on-anthropics-claude-conjectures-23-were-test-sites-held-out-before-alignment-8e81e5500051).
- **19 December 2026** — Submitted [feedback](#appendix-a-feedback-to-anthropic) to Anthropic on [Genome Gazing #23](https://conjectures.claude.com/genome-gazing/23).
