## Estimate centrality

The `gpseqc_estimate` script allows to estimate regional nuclear centrality based on a multi-condition GPSeq experiment. Run `gpseqc_estimate -h` for more details.

#### Minimum options

The minimum input of the `gpseqc_estimate` script are an output directory (specified with the `-o` option) and at least 2 (or 3 when using `-n`) bedfiles that should be provided **in order** of **increasing** conditions of digestion.

#### Binning

* For **chromosome wide** bins: use the default, no need to change anything.
* For **sub-chromosomal non-overlapping** bins: set the size of your bins using the `-s` option.
* For **sub-chromosomal overlapping** bins:  set the size and step of your bins with the `-s` and `-p` options respectively.
* To estimate centrality of a **custom list of bins**: provide a bed files with the bins of interest using the `-b` option.

#### Coverage considerations - grouping

If you do not sequence with deep coverage, it is advisable to group the reads into bins (groups) that will be used as cutsites. Specify the size of the groups with the `-g` option.

#### Normalization

Use the `-n` option to automatically normalize over the last condition (expected to be at least over-night, i.e., assumed to approximate accessibility).

#### Which cutsites to consider? (cutsite domain)

To change the cutsites considered in the analysis, use the `-c` option and select one of the following:

1. **Universe**: all cutsites in the genome are considered. Requires a bed file containing the cutsite locations, provided with the `-l` option.
2. **Union**: cutsites restricted in **any** of the conditions are considered.
3. **Separated** (default): the cutsite domain is condition specific and includes all the cutsites restricted in that condition.
4. **Intersection**: only cutsites restricted in **all** conditions are considered.

#### Additional settings

- `-t` to provide a number of threads to be used for parallelization (default: 1).
- `-r` and `-u` to proived respectively a prefix/suffix to the output files.
- `-d` to trigger debug mode.
- `-e` to specify a list of metrics **not** to be calculated.
- `-i` to specify the **only** metrics that should be calculated.
- `-T` to provide the path to the temporary folder. If the temporary folder is located on a solid state drive the pipeline will take shorter times than with normal drives.

## Compare ranks

The `gpseqc_compare` script allows to compare different regional centrality ranks. Run `gpseqc_estimate -h` for more details.

**NOTE: the `gpseqc_compare` script is not available yet. Please, use the old `gpseqc_compare_legacy` script instead (more info with `-h`).**