# Sharp higher integrability under an outer dilatation bound

**Yongjin Chen (陈永金) and Yibin Zhong (钟仪斌)** · Preprint · 24 December 2026

[English paper (PDF)](Gehring-EN.pdf) · [中文论文（PDF）](Gehring-ZH.pdf) · [Sources and verification materials](Gehring-sources.zip)

We present a candidate proof of sharp higher integrability under a bound K > 1 on outer dilatation. The proposed upper endpoint is nK/(K−1). In odd dimensions at least five, the argument uses finite inequalities on continuous parameter regions.

## 外畸变有界映射的最优高阶可积性

本文提出外畸变上界 K > 1 下高阶可积性的候选证明，预期临界指数为 nK/(K−1)。至少五维的奇数维情形涉及连续参数区域上的有限不等式核验。本文只讨论外畸变版本，整体论证尚待独立审查。

## About this version

This preprint awaits independent peer review. Both editions describe the use of generative AI and the scope of the mathematical and computational checks. Please see [CITATION.cff](CITATION.cff) for citation metadata and [SHA256SUMS](SHA256SUMS) for file checksums.

Extract [Gehring-sources.zip](Gehring-sources.zip) before running the commands below.

## Building the papers

Use XeLaTeX with AMS packages, Latin Modern, xeCJK and Fandol. Run twice or until references stabilize.

~~~sh
xelatex main.tex
xelatex main.tex
xelatex chinese.tex
xelatex chinese.tex
~~~

## Checking the calculations

From the extracted directory, use Python 3.10 or later with assertions enabled.

~~~sh
cd Supplement
python3 -I -S src/GORDIAN-SUMMIT-02-gehring-exact.py --workers 4
python3 -I -S src/verify_review.py --workers 4
~~~

Check all 240 regions and require FULL from the second command. Both integer checks share the analytic reduction. The Lean file in formal/ covers selected identities and inequalities. The AI-generated argument and the reduction await independent mathematical review. No priority claim is made.
