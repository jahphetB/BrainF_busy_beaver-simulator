# Related work and scope of the evidence

This focused review covers the eight sources in the [bibliography](references.bib),
checked on 20 October 2026. It compares the questions, execution rules and
methods most relevant to the [paper](report.md). It is not a systematic review.
External experiments were not independently reproduced.

| Paper reference | Verified source and use | Limits on comparison |
| --- | --- | --- |
| [1] Radó, 1962 | [Publisher metadata and abstract](https://onlinelibrary.wiley.com/doi/abs/10.1002/j.1538-7305.1962.tb00480.x): title, author, volume 41(3), pp. 877-884 and DOI checked. Historical origin of the problem. | The historical attribution uses the publisher’s abstract. See [2] for the runtime definition. |
| [2] Aaronson, 2020 | [Author-hosted survey](https://www.scottaaronson.com/papers/bb.pdf), pp. 1-2: runtime maximization over halting, blank-tape Turing machines. Year also checked on the author's [announcement](https://scottaaronson.blog/?p=4916). | The survey provides the runtime definition used for comparison. |
| [3] Cristofani, undated | [Language reference](https://brainfuck.org/brainfuck.html): instructions, matching brackets, jump after matching opening bracket, implementation variations. | Our clamped boundary and EOF-zero are explicitly selected dialect rules. |
| [4] Čibej, Robič and Mihelič, 2014 | [Author-uploaded full manuscript](https://www.researchgate.net/publication/267327970_Empirical_Estimation_of_the_Halting_Probabilities), sections 2-4: six-command grammar, uniform generation, sampled runtimes and changed loop semantics. Conference/year corroborated by [University of Ljubljana](https://www.fmf.uni-lj.si/en/study-mathematics/programmes/2isrm/2026/courses/266/). | The authors sample a different set of programs and use a time threshold to estimate nontermination. Here a timeout leaves the program undecided. |
| [5] Eterevsky, undated | [Original repository README](https://github.com/eterevsky/beaver), Method/Dialect/Results: runtime and visited-cell searches, invariant reasoning, no I/O, overflow termination on cell arithmetic and left boundary. | Reported enumeration through 18 and resolution through 12 are the author's claims, not reproduced here. Numeric records cannot be ranked against our wrapping-cell model. |
| [6] Calude and Stay, arXiv v4 (2007) | [Author preprint](https://arxiv.org/abs/cs/0610153v4): probabilistic runtime results assume a distribution over time. | Does not certify our individual cutoff cases as nonhalting. The paper cites the January 2007 preprint. |
| [7] Soler-Toscano et al., 2014 | [Publisher article](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0096223): authors, date, 9(5):e96223, DOI. Uses output frequencies of small Turing machines to approximate complexity. | This work does not validate our conditional outcome frequencies as exact Kolmogorov complexity. |
| [8] Faase, undated | [Author's page](https://www.iwriteiam.nl/Ha_bf_numb.html): short programs generating numeric constants, with a required final cell/pointer configuration. | Numeric magnitude is a different objective from emitted byte count or runtime. |

## What the comparison supports

Earlier work covers Brainfuck enumeration, runtime and memory searches, and
the influence of execution rules. Different command sets, overflow behavior
and scoring criteria prevent direct ranking across these studies.

The [baseline comparison](../docs/AUDIT.md) reproduces the original length-four
experiment. The [larger study](../docs/RESULTS.md) adds paired measurements,
the runtime and output distributions, and examples that can be checked against
the interpreter. The proof for four growing-tape loops applies to those programs
under the specified rules.

These materials support reproducible comparisons. They do not establish a
new enumeration method, a Busy Beaver record, a complexity theorem or a
compression advantage.
