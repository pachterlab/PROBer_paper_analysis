# Corrections

Figure and table numbers refer to [Li et al., *Cell Systems* **4**, 568–574.e7 (2017)](https://doi.org/10.1016/j.cels.2017.04.007).

### [Table S7](Table_S7.pdf)

For reads that map to multiple locations, Table S7 compares PROBer’s allocation with assigning equal weight to each location. The [evaluation code](../scripts/detectMotif.cpp#L56-L71) saved only the first motif in a window extending 100 nucleotides in either direction. A match 80 nucleotides upstream could therefore hide a match at the location itself in [all five smaller windows](../scripts/calcWeightedMotifRate.cpp#L38-L51).

We reproduced all 24 published percentages from the public data. With the same weights, we counted each location once if any motif started within the specified radius. For HNRNPC at 10 nucleotides, the hit rate rose from 22.65% to 44.58% for PROBer and from 23.25% to 43.14% for the baseline.

The correction reverses the HNRNPC comparisons at 10, 20 and 30 nucleotides in favor of PROBer. **PROBer has the higher motif hit rate in [all 12 comparisons](Table_S7.csv), up from 9 of 12.** The error was confined to the evaluation and did not affect the read allocations.

### Table S5

The same error affects the calculation at radii of 10–50 nucleotides for the four eCLIP datasets in Table S5. Those rates remain to be recomputed. The 100-nucleotide rates in both tables and the [separate peak analysis](../scripts/countMotifRate.cpp#L56-L72) in Figure 3B and Table S6 are unaffected.

### Other corrections

- **Figures S2D,E and S3C,D.** Page e5 overstates the comparison with RSEM + PROBer\*. PROBer has higher [median correlations](inputs/published_medians.csv) in the first three expression groups. In the highest group the displayed medians agree after [rounding the correlations](../scripts/analyzeResAC#L96-L105).
- **[Method S1](https://ars.els-cdn.com/content/image/1-s2.0-S2405471217301394-mmc2.pdf), equation (6).** The background term in both lines should be $\alpha_0 P(r,q\mid i=0)$. The [software](https://github.com/pachterlab/PROBer/blob/ab58e11c8dc1dd3bda8dc0cef216a46bf7b8ead3/src/EM.cpp#L290-L297) already includes the background weight.
- **Method S1, Section 5.3.** The [clustering code](https://github.com/pachterlab/PROBer/blob/ab58e11c8dc1dd3bda8dc0cef216a46bf7b8ead3/src/analyze_iCLIP.cpp#L331-L348) rounds $10p$ to the nearest integer, giving labels 0 through 10. Section 5.3 describes ten equal bins. For paired-end reads the [code](https://github.com/pachterlab/PROBer/blob/ab58e11c8dc1dd3bda8dc0cef216a46bf7b8ead3/src/PROBerReadModel_iCLIP.hpp#L145-L166) also uses the fragment length distribution.
- **Method S1, Appendix A.** In the proof of Theorem 1 the last sign check for $\beta$ should use $\beta=1-1/n$. The text repeats the lower endpoint $1/n$.

[Reproduce Table S7](correction.ipynb) · [Code fix](nearest.patch)
