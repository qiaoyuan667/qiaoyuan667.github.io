# Publication citations

`app/data/citations.json` contains the manually verified citation records and the arXiv-provided BibTeX for each publication. `app/components/CitationButton.tsx` renders the count and dialog. Counts are derived from `citingPapers.length`; there is no separate count to maintain.

## Counting and evidence

- Include a citing paper only after checking that its reference list identifies the target publication (title, authors, and arXiv ID or DOI where available).
- Use one stable ID per citing work. Merge preprint, revised, and published versions; multiple mentions in one paper count once for each target work.
- Link the paper title to its landing page. Link `evidenceUrl` to the checked HTML bibliography entry or the exact PDF page. Pin the arXiv version used as evidence.
- Record `verifiedOn` for each reference check. Update the publication's `checkedOn` only after reviewing its list.
- Do not import citation counts from Google Scholar or another index. Indexes and search results are discovery leads, not evidence.
- A list with no verified entries is not evidence that no citations exist. The dialog states this explicitly.
- Citation relationships are displayed together without an author-overlap classification.

## Updating

Add or revise the appropriate record in `app/data/citations.json`. Get the target paper's BibTeX from its `bibtexSource` (the arXiv BibTeX endpoint), retaining the full author list. The BibTeX currently identifies the arXiv version; publication venue labels on the homepage are maintained separately.

Run `npm run build:pages` and preview the static `out/` directory. Check the affected button, BibTeX copy, evidence links, dialog closing, and narrow-screen layout. A push to `main` triggers the existing GitHub Pages deployment.

## Check on 9 November 2026

| Publication | Verified citing papers |
| --- | ---: |
| POLAR-Bench | 7 |
| Are Near-Tied LLM Rankings… | 2 |
| What Makes Something Hard(er)? | 1 |
| SkillEval | 0 verified so far |
| TUPLE-Bench | 1 |
| Last Translation Benchmark | 5 |

This is a verified lower bound, not an exhaustive citation index. All evidence links are stored with the corresponding record. The POLAR-Bench list includes CAROB (ACL Findings EMNLP 2026, bibliography on PDF page 12). The work at arXiv:2607.02814 is listed under the checked v2 full-text title, *Faithful Delegates? Benchmarking the Fiduciary Duties of LLM Negotiating Agents*; its abstract page and some indexes use the earlier title *SovereignNegotiation-Bench*.

The 5 November check reconfirmed all 14 previously recorded citation relationships and added one newly verified citing paper for Last Translation Benchmark: [Findings of the WMT26 General Machine Translation Shared Task: Contrastive Dynamic Human Evaluation at Scale](https://aclanthology.org/2026.wmt-main.48/). Its bibliography on [PDF page 37, printed page 909](https://aclanthology.org/2026.wmt-main.48.pdf#page=37) explicitly lists *Last translation benchmark*, Zouhar et al. (2026b), arXiv:2609.04173. This is newly verified here; the citing paper was published in October 2026.

Discovery included public web searches and the Semantic Scholar and OpenAlex citation relationships, followed by full-text checks. The existing citing papers' latest arXiv versions were also reviewed for additional references. Database counts were not substituted for the verified lists.

The 9 November check reconfirmed all 15 existing citation relationships. A subsequent user-supplied Google Scholar lead revealed a paper missed by the initial discovery pass: Pranay Mahendrakar's [A Hard-Task Gain Is Not a Change of Shape](https://zenodo.org/records/23981037), published on 5 November 2026. Its [bibliography on PDF page 15](https://zenodo.org/records/23981037/files/a-hard-task-gain-is-not-a-change-of-shape.pdf#page=15) explicitly identifies Zheng and Yang (2026), the complete Near-Tied Rankings title, arXiv:2609.00482, and DOI:10.48550/arXiv.2609.00482. This raises that paper's verified count from 1 to 2 and the sum across publications from 15 to 16. No references to the other five target publications were found in this PDF. The Zenodo concept ID 23981036 identifies the work across versions; the author-site and Life of Research copies are not additional citing works.

Future discovery passes should explicitly inspect available Google Scholar citing-article lists as leads and include author-hosted and Zenodo papers, without adopting their displayed counts. Preserve the initial audit and record follow-up discoveries separately so an incomplete search is not mistaken for evidence of no new citations.

## Check on 30 November 2026

Ron Keinan and Reut Tsarfaty cite *Last Translation Benchmark* in [Lost in Translation, Found in Other Benchmarks: Cross-Task Transfer for Natural Language Inference](https://arxiv.org/abs/2611.37176). Their [reference list](https://arxiv.org/html/2611.37176v1#bib.bib64) identifies Zouhar et al. (2026) and arXiv:2609.04173. Section 7 cites the work as an example of a human-authored set of difficult translation cases. This brings the verified count for *Last Translation Benchmark* from 5 to 6 and the sum across the six homepage papers from 16 to 17.

### SquidAgent follow-up

The [NeurIPS entry](https://neurips.cc/virtual/2026/poster/155478) uses the earlier title *Rethinking Parallel Multi-Agent Systems: A Cost-Aware Framework for Efficient Coordination*. The 30 November check left this candidate pending because arXiv v1 lacked the reference and the conference PDF was inaccessible. The 4 December check below resolves it.

## Check on 2 December 2026

| Publication | Verified citing papers | New bibliography evidence |
| --- | ---: | --- |
| Are Near-Tied LLM Rankings Robust to Family-DIF-Guided Benchmark Recomposition? | 2 → 3 | Justin Li, [Which population does a benchmark ranking describe?](https://arxiv.org/abs/2611.36400). [Reference 27](https://arxiv.org/html/2611.36400v1#bib.bib27) lists Zheng and Yang and arXiv:2609.00482v2. |
| TUPLE-Bench | 1 → 2 | Bo Li et al., [Fast Decisions, Hidden Risks: Measuring the Security Portrait of System One Model Applications from Jev and Beyond](https://arxiv.org/abs/2611.38709). [The Yang et al. (2026b) entry](https://arxiv.org/html/2611.38709v1#bib.bib50) lists all five authors and arXiv:2610.23668. |

The verified total across the six homepage papers rose from 17 to 19.

## Check on 3 December 2026

Two additional papers list Zheng and Yang’s *Are Near-Tied LLM Rankings Robust to Family-DIF-Guided Benchmark Recomposition?* (arXiv:2609.00482) in their references.

- Guan-Yuan Chen, Ya-Fen Yeh, and Von-Wun Soo, [Does Adaptive Testing Resist Contamination? An Audit of Two Released LLM Evaluators](https://zenodo.org/records/24697625). [References, PDF p. 19](https://zenodo.org/records/24697625/files/does-adaptive-testing-resist-contamination-v12.pdf#page=19).
- Sharven Rane, [Lineage Is Not Ability, and Twins Are Not Lineage: Dependence-Aware Differential Item Functioning Across Open Language Model Families](https://zenodo.org/records/24326150). [References, PDF p. 15](https://zenodo.org/records/24326150/files/rane2026_lineage_is_not_ability_preprint.pdf#page=15).

The verified count for this paper rose from 3 to 5. The six homepage papers now have 21 verified citation relationships in total.

A follow-up check found a third citing paper, Pavan Reddy Mogili’s [Count Lineages, Not Checkpoints: LLMs Are Not Independent Test-Takers](https://zenodo.org/records/24722652). The [references on PDF page 18](https://zenodo.org/records/24722652/files/count-lineages.pdf#page=18) list Qiaoyuan Zheng and Yiqu Yang, the full Near-Tied Rankings title, and arXiv:2609.00482. This brings Near-Tied Rankings to 6 and the verified total across the six publications to 22.

## Check on 4 December 2026

The NeurIPS 2026 version of *SquidAgent: Parallelize Wisely, Coordinate Efficiently* lists Qiaoyuan Zheng, Yiqu Yang, Qi Gao, and Imanol Schlag, the full POLAR-Bench title, and arXiv:2605.19127 in the first reference on page 17. Page 30 cites Zheng et al. (2026a) in a discussion of privacy leakage and unauthorized content reuse. [References, PDF p. 17](https://openreview.net/pdf?id=5ISO2WDCul#page=17) · [Discussion, PDF p. 30](https://openreview.net/pdf?id=5ISO2WDCul#page=30)

The conference paper and arXiv:2610.08647 count as one citing work. POLAR-Bench rose from 7 to 8 verified citing papers, bringing the total across the six homepage publications to 23.

## Check on 7 December 2026

Jasper Burns et al. cite POLAR-Bench in *AgentMixerBench*. Their bibliography lists Zheng, Yang, Gao, and Schlag, the full title, and arXiv:2605.19127. POLAR-Bench rose from 8 to 9 verified citing papers, bringing the total across the six homepage publications to 24. [Reference in AgentMixerBench](https://arxiv.org/html/2612.06945v1#bib.bib44)

## Check on 10 December 2026

Bhrij Patel and colleagues cite *SkillEval* in [Hierarchical Capability Diagnosis](https://arxiv.org/abs/2612.12011). The [Arda et al. (2026) entry](https://arxiv.org/html/2612.12011v1#bib.bib2) lists the full title, all six authors, and arXiv:2610.28767. This is the first verified citing paper for *SkillEval*, bringing the sum across the six homepage papers from 24 to 25.

## Check on 11 December 2026

Dorothée Behr and Ulrike Efu Nkong cite *Last Translation Benchmark* in version 2.0 of their [GESIS guide to questionnaire translation](https://doi.org/10.15465/gesis-sg_043_v2). The last entry on [PDF page 26](https://www.gesis.org/fileadmin/upload/microsites/gesis-guides/Survey_Guides/PDFs_Guidelines/Behr_EfuNkong_2026_Questionnaire_Translation_G_043_v2.0.pdf#page=26) lists Zouhar et al. (2026), the title, arXiv:2609.04173, and DOI 10.48550/arXiv.2609.04173. This brings the verified count for *Last Translation Benchmark* from 6 to 7 and the total across the six homepage papers from 25 to 26.

## Check on 14 December 2026

Yi-Kai Yang and colleagues cite POLAR-Bench in *Distinguishing Abstraction from Withholding in LLM Agent Privacy Evaluation*. Reference [9] lists Zheng, Yang, Gao, and Schlag, the full title, and arXiv:2605.19127. POLAR-Bench rose from 9 to 10 verified citing papers, bringing the total across the six homepage papers from 26 to 27. [Reference 9 in the full text](https://arxiv.org/html/2612.18837v1#bib.bib16)

## Check on 17 December 2026

Abhay Mettu’s November paper [Benchmarks Are Measurement Instruments](https://www.abhaymettu.com/research/benchmeasure/) cites *Are Near-Tied LLM Rankings Robust to Family-DIF-Guided Benchmark Recomposition?* [Reference 41 on PDF page 12](https://raw.githubusercontent.com/abhaymettu/benchmeasure/c70ce0da5f7e1de61027169202bb38ea2423f3dc/paper/benchmeasure.pdf#page=12) lists Qiaoyuan Zheng, Yiqu Yang and the full title. The [paper’s bibliography source](https://github.com/abhaymettu/benchmeasure/blob/c70ce0da5f7e1de61027169202bb38ea2423f3dc/paper/refs.bib#L151-L157) confirms arXiv:2609.00482. This brings the verified count for Near-Tied Rankings from 6 to 7 and the total across the six homepage papers from 27 to 28.

## Check on 18 December 2026

Vadim Liventsev and colleagues include POLAR-Bench in the [benchmark catalogue](https://arxiv.org/html/2612.26529v1#S2.T1.42.24) of *Long-Horizon Security, Short-Horizon Benchmarks*. Their [Zheng et al. (2026a) reference](https://arxiv.org/html/2612.26529v1#bib.bib196) on [PDF page 16](https://arxiv.org/pdf/2612.26529v1#page=16) gives the full title, all four authors and the NeurIPS Evaluations and Datasets Track. The entry omits the arXiv number. The [NeurIPS record](https://neurips.cc/virtual/2026/poster/139312) links to the [project page](https://qiaoyuan-zheng.com/POLAR-Bench/), which identifies the paper as [arXiv:2605.19127](https://arxiv.org/abs/2605.19127). POLAR-Bench rose from 10 to 11 verified citing papers, bringing the total across the six homepage papers from 28 to 29.

## Check on 25 December 2026

Haotian Chen cites POLAR-Bench in [Auth2State](https://arxiv.org/abs/2612.40465). The [Zheng et al. (2026) entry](https://arxiv.org/html/2612.40465v1#bib.bib53) on [PDF page 11](https://arxiv.org/pdf/2612.40465v1#page=11) lists the full title and all four authors and links to the [conference version](https://openreview.net/forum?id=Y4sDfO3t6Q). The [NeurIPS listing](https://neurips.cc/virtual/2026/poster/139312) links to the [project page](https://qiaoyuan-zheng.com/POLAR-Bench/), which identifies [arXiv:2605.19127](https://arxiv.org/abs/2605.19127). This raises the verified count for POLAR-Bench from 11 to 12 and the total across the six homepage papers from 29 to 30.

## Check on 29 December 2026

Minghao Wu and colleagues cite Last Translation Benchmark in [MT-Marathon](https://arxiv.org/abs/2612.44844). The [Zouhar et al. (2026) reference](https://arxiv.org/html/2612.44844v1#bib.bib19) on [PDF page 10](https://arxiv.org/pdf/2612.44844v1#page=10) lists the title, authors and arXiv:2609.04173v2. This raises the verified count for Last Translation Benchmark from 7 to 8 and the total across the six homepage papers from 30 to 31.

## Check on 1 January 2027

Yuxing Han cites *Are Near-Tied LLM Rankings Robust to Family-DIF-Guided Benchmark Recomposition?* in the 30 December 2026 Zenodo preprint [Same Leaderboard, Different Winners: How Much Evidence Is Enough?](https://zenodo.org/records/25784735). [Reference 77 on PDF page 13](https://zenodo.org/records/25784735/files/Preprint.pdf#page=13) lists Qiaoyuan Zheng and Yiqu Yang, the full title and arXiv:2609.00482. Zenodo concept ID 25784734 identifies the work across versions. The verified count for Near-Tied Rankings rose from 7 to 8 and the total across the six homepage papers from 31 to 32.
