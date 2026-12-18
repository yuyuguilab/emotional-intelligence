**English** | [简体中文](README.zh-CN.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25366040.svg)](https://doi.org/10.5281/zenodo.25366040)

# Emotional Intelligence: Definition, Clarification, Criteria, and Boundaries

**Yugui Yu** (YYG Strategy Lab)

Tenth paper of the [human-referential fitting theory](https://github.com/yuyuguilab/practice-fitting-theory) program. Scores of large models on emotional intelligence point to opposite conclusions: some benchmarks suggest that emotional intelligence nearly coincides with general intelligence, others that models fall far short of humans. This paper extends the conceptual tools of the theory to this term and asks where the criteria are placed:

- **Definition** — under the name “emotional intelligence” there are two objects of measurement, that is, two constructs; only the ability construct qualifies as a capacity concept, and psychometrically it is a group factor correlated with general intelligence. Emotional intelligence as an ability, functional emotional states, and felt experience are three objects; the benchmarks examined measure only the first.
- **Clarification** — the scoring keys of ability tests come from three sources (norms, experts, theory) and take four forms (consensus norms, expert consensus, veridical keys, expert judgment), all on the human side. Ability-test item formats carry keys derived from a sample, so the tests straddle the capacity concept and the sample concept; for a system fitted to a corpus from the population the norm comes from, agreeing with the norm is the direct product of fitting. No key used by large-model benchmarks leaves human judgment either; along EQ-Bench the reference standard moved from author-written answers to model judges. “Surpasses humans” and “falls short of humans” flip with the scoring key, the items, and the human sample; in open-ended evaluation the scalable preference signal leans toward endorsement.
- **Criteria** — the paper proposes a reading that awaits testing: for a large model fitted to a corpus from the same population as the scoring key, a high score is, first of all, a fitting reading relative to that population and does not independently establish ability; evidence of ability must come from transfer beyond the key (the population axis, the expertise axis, worst cases, rewording). Three predictions can be tested.
- **Distinctions and position** — emotional intelligence is contained in social intelligence but differs in the structure of its criteria, and neither it nor felt experience entails the other. None of the three frequently cited AGI capability frameworks (CHC definition, levels of AGI, cognitive taxonomy) accommodates emotional intelligence as a construct in its own right. The paper closes with eight falsification clauses, three questions for new benchmarks, and three open empirical questions.

## Build

```bash
tectonic paper_zh.tex   # Chinese edition (Fandol fonts fetched on first run)
tectonic paper.tex      # English edition
```

Requires [tectonic](https://tectonic-typesetting.dev/). The first run downloads the CTAN bundle over the network; later builds work offline with `tectonic --only-cached`.

## Contents

- `paper_zh.tex` / `paper_zh.pdf` — Chinese
- `paper.tex` / `paper.pdf` — English
- `references.bib` — shared bibliography (104 entries, numbered by first citation in both editions)

## Cite

Yugui Yu. *Emotional Intelligence: Definition, Clarification, Criteria, and Boundaries*. Zenodo, v1.0.0. doi:[10.5281/zenodo.25366040](https://doi.org/10.5281/zenodo.25366040) (concept DOI; resolves to the latest version)

```bibtex
@article{yu2026emotional,
  author  = {Yugui Yu},
  title   = {Emotional Intelligence: Definition, Clarification, Criteria, and Boundaries},
  journal = {Zenodo},
  year    = {2026},
  version = {v1.0.0},
  doi     = {10.5281/zenodo.25366040},
  url     = {https://doi.org/10.5281/zenodo.25366040}
}
```

## License

The paper (both editions and the bibliography) is licensed CC BY 4.0; the repository files are licensed MIT. Author: Yugui Yu (YYG Strategy Lab).
