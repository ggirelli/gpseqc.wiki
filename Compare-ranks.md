The `gpseqc_compare` script calculates the [distance](Distances) between a pair of centrality rankings, obtained with `gpseqc_estimate`. The workflow behind it is the following:

1. **Read** and **parse** ranking tables.
2. **Subset** ranking tables to the same genomic regions.
3. Calculate the pair-wise **distance** between all the metrics of the two tables.
4. **Shuffle** N times the tables to generate a random distribution of distances.
5. Use the random distribution to calculate a **p-value** of the original distance.
6. Write **output** and plot.

Use the `--no-test` option to run only steps 1-3 with minor output and computation time.

### Distance calculation

Three distance types are available in `gpseqc_compare` through the `-d` option:

* **kt**: Kendall tau distance.
* **ktw**: weighted Kendall tau distance.
* **emd**: Earth Mover's Distance.

More details on the distances and how to choose at the [Distances](Distances) page.

### Building random distribution

The random distribution is used to calculate a **p-value** of the original distance, which gives the probability of having a more extreme (similar or different) rank when randomly shuffling the ranks.

To obtain a proper **p-value**, the size of the sample used to build the random distribution must be large enough. You can change it with the `-n` (or `--niter`) option, which is 5000 by default.

## How to interpret the output of `gpseqc_compare`

The following files are created when running comparing two rankings:

* **norm.rank_cmp.pdf**: one page per pair of metrics, showing the histogram of distances calculated on shuffled ranks in orange, the actual distance as a vertical dashed red line, and 0.05 and 0.01 as solid vertical light-blue and blue lines, respectively.
* **dist.rank_cmp.pdf**, **pval.rank_cmp.pdf**: two heatmaps, respectively with the calculated distances/p-values.
* **dist.rank_cmp.tsv**, **pval.rank_cmp.tsv**: two tables, respectively with the calculated distances/p-values.
* **output.rank_cmp.pickle**: a compressed Python object containing a number of intermediate results, for advanced users and debugging purposes only.
* **settings.rank_cmp.txt**: the settings of the comparison, useful when reporting bugs.