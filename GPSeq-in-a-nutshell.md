### GPSeq in a nutshell

**GPSeq generates growing rings of digestion, as confirmed by super-resolution microscopy (STED). Here, we aim at estimating a genomic region's nuclear 3D position (relative to the nuclear center/lamina) through the combined analysis of sequencing data coming from multiple GPSeq conditions.**

#### Introduction

The **GPSeq** technique uses a restriction enzyme to cut, with different probability, peripheral and central loci in fixed nuclei. The restricted sites are then ligated to a linker, compatible with both imaging and sequencing.

Imaging is generally used as a validation step, to verify that restriction was properly performed and that growing rings of digestion were generated (confirmed by STED). On the other hand, information on the restricted regions sequence can is obtained through sequencing.

Usually, a GPSeq experiment consists of a series of conditions in which the restriction happens with increasing probability towards the nuclear center. Thus, a non-trivial challenge is to estimate the radial position of a genomic locus or region in a nucleus.

##### Data description

Let's focus on a GPSeq experiment ![E] comprising ![n+1] conditions ![D]:

![Edef]

where with ![D_0] we indicate a negative condition with no restricted cutsites and, thus, no reads. Each condition ![D_i] is characterized by different number of cells ![N_C(D_i)] and reads ![N_R(D_i)], with ![N_C(D_0)>0] and ![N_R(D_0)=0].

It is important to notice how the maximum resolution of a GPSeq experiment is at single-cutsite, as the cutsite is where de-duplicated reads are located. In other words, the *cutsite* is GPSeq's unit of measure.

Depending on the restriction enzyme, e.g., 4 bp or 6 bp cutter, cutsites are more or less sparse, allowing to achieve a higher or lower theoretical maximum resolution (![TMR]). The real maximum resolution (![RMR]) is always lower than the theoretical maximum resolution (![RMR<TMR]), as some reads are lost during sequencing and some cutsites are never digested.

Also, notice that each cutsite can have up to ![N_C(D_i)] reads as, after de-duplication, a read represents a digestion event occurring in one cell.

#### Probability of restriction

Let's define a genomic region ![wdef] located on chromosome ![c] between the genomic coordinates ![f] \(first) and ![l] \(last). Taking into account that GPSeq captures restriction events, and that we focus only on restricted cutsite, we can define the probability of digesting ![w] as:

![Pdef]

where ![N_R(w,D_i)] is the number of de-duplicated reads mapping to ![w] in condition ![D_i], and ![N_s(w,D_i)] is the number of cutsites in ![w] in condition ![D_i] considered in the analysis (2.c).

In other words, we normalize the number of restriction events in a genomic region by the number of restriction events in the condition and the number of considered cutsites in the region itself; this makes ![P(w,D_i)] comparable across different regions and different conditions.

The number of reads in the region ![w] in condition ![D_i] is:

![NRdef]

where ![s_i] is the ![i]-th cutsite in ![w]. Remember that a cutsite ![sdef] is, essentially, a small region; then:

![sderiv]

In other words, we consider a cutsite ![s] as belonging to region ![w] when region and site are on the same chromosome and the site start position is included in the region.

Additionally, we degine a **non-empty cutsite** as a cutsite with at least a mapped de-duplicated read, corresponding to a cutsite being restricted in a cell and being sampled during the sequencing run.

![NRcond]

#### Restriction event count: average and variance

Let's consider a genomic region ![w] comprising ![k] units (single/grouped-cutsites, see 2.d), we can define a mean (![E]) and variance (![V]) of the restriction events count in the units of the window.

![Edef]

![Vdef]

Please, not that ![V] is a sample variance (normalized over ![k-1]).

[w]: http://chart.apis.google.com/chart?cht=tx&chl=w
[k]: http://chart.apis.google.com/chart?cht=tx&chl=k
[E]: http://chart.apis.google.com/chart?cht=tx&chl=E
[V]: http://chart.apis.google.com/chart?cht=tx&chl=V
[n+1]: http://chart.apis.google.com/chart?cht=tx&chl=n%2B1
[D]: http://chart.apis.google.com/chart?cht=tx&chl=D
[Edef]: http://chart.apis.google.com/chart?cht=tx&chl=E=\left{D_0,D_1,D_2,...,D_n\right}
[D_0]: http://chart.apis.google.com/chart?cht=tx&chl=D_0
[D_i]: http://chart.apis.google.com/chart?cht=tx&chl=D_i
[N_C(D_i)]: http://chart.apis.google.com/chart?cht=tx&chl=N_C(D_i)
[N_R(D_i)]: http://chart.apis.google.com/chart?cht=tx&chl=N_R(D_i)
[N_C(D_0)>0]: http://chart.apis.google.com/chart?cht=tx&chl=N_C(D_0)>0
[N_R(D_0)=0]: http://chart.apis.google.com/chart?cht=tx&chl=N_R(D_0)=0
[TMR]: http://chart.apis.google.com/chart?cht=tx&chl=TMR
[RMR]: http://chart.apis.google.com/chart?cht=tx&chl=RMR
[RMR<TMR]: http://chart.apis.google.com/chart?cht=tx&chl=RMR<TMR
[wdef]: http://chart.apis.google.com/chart?cht=tx&chl=w=\left{c_w,f_w,l_w\right}
[Pdef]: http://chart.apis.google.com/chart?cht=tx&chl=P(w,D_i)=\frac{N_R(w,D_i)}{N_R(D_i){\cdot}N_s(w,D_i)}
[c]: http://chart.apis.google.com/chart?cht=tx&chl=c
[f]: http://chart.apis.google.com/chart?cht=tx&chl=f
[l]: http://chart.apis.google.com/chart?cht=tx&chl=l
[N_R(w,D_i)]: http://chart.apis.google.com/chart?cht=tx&chl=N_R(w,D_i)
[N_s(w,D_i)]: http://chart.apis.google.com/chart?cht=tx&chl=N_s(w,D_i)
[P(w,D_i)]: http://chart.apis.google.com/chart?cht=tx&chl=P(w,D_i)
[NRdef]: http://chart.apis.google.com/chart?cht=tx&chl=N_R(w,D_i)=\sum_{j=1}^{N_s(w,D_i)}{N_R(s_j,D_i)}
[s_i]: http://chart.apis.google.com/chart?cht=tx&chl=s_i
[sdef]: http://chart.apis.google.com/chart?cht=tx&chl=s=\{c_s,f_s,l_s\}
[sderiv]: http://chart.apis.google.com/chart?cht=tx&chl=s{\in}w{\Longleftrightarrow}f_w{\leq}f_s{\lt}l_w{\wedge}c_s{\equiv}c_w
[NRcond]: http://chart.apis.google.com/chart?cht=tx&chl=N_R(s_{\emptyset},D)=0
[Edef]: http://chart.apis.google.com/chart?cht=tx&chl=E(w,D_i)=\frac{1}{k}\cdot\sum_{j=1}^k{N_R(s_j,D_i)}
[Vdef]: http://chart.apis.google.com/chart?cht=tx&chl=V(w,D_i)=\frac{1}{k-1}\cdot\sum_{j=1}^k{(N_R(s_j,D_i)-E(w,D_i))^2}
[k-1]: http://chart.apis.google.com/chart?cht=tx&chl=k-1
