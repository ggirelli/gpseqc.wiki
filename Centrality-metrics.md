It is also important to notice that our aim is to produce an *estimate*, not a *metric*. A metric has to have specific mathematical characteristics that are not in the scope of the current study. The estimates can be seen as an approximated distance of a genomic region from the nucleus center, but do not provide information on inter-region distances.

Different approaches can be used to estimate centrality by analyzing GPSeq sequencing data (b-c) and combining the conditions of an experiment (a).

In this section, we note a centrality estimate as ![Cxy], where ![x] provides the estimate type and ![y] provides the way of combining multiple conditions.

### a) Combining multiple conditions in one estimate

As previously stated, a GPSeq experiment is an ensemble of multiple digestion conditions. Thus, a centrality estimate should make use of the data coming from multiple conditions to approximate a region's position in a more accurate way. We envision three different approaches for combining multiple conditions in one estimate:

1. The **two-points** (![2p]) approach takes into account only first ![D_1] and last ![D_n] condition.
2. The **fixed** (![f]) approach compares each condition ![D_i] with the first ![D_1] (![irange]).
3. The **global** (![g]) approach compares each condition ![D_i] with the previous ![D_i-1] \(![irange2]).

### b) Probability-based

Centrality estimates can be defined based on the [probability of restriction](GPSeq-in-a-nutshell#probability-of-restriction) or with slightly different definitions.

#### b.I) Probability of restriction (![p])

Reasoning that a central chromosome should have more reads in higher conditions compared to the initial one, we can estimate centrality of the region ![w] as the ratio betwen the probability of restriction of two conditions.

![Cp2p]

![Cpf]

![Cpg]

#### b.II) Cumulative probability of restriction (![cr])

Given the variety of behaviours that ![NR] can assume at increasing condition, we define the same measure as before on the cumulative probability.

We define the cumulative probability as:

![PC]

Then:

![Ccr2p]

![Ccrf]

![Ccrg]

#### b.III) Ratio of cumulative restriction counts (![rc])

Another way to define the cumulative probability is to use the ratio of the cumulative restriction counts in a region, across condition, over the sum of the total number of reads in those conditions.

We define the cumulative probability as:

![Pr]

Note that ![Ns] depends on the condition ![D_i] only when the cutsite domain is considered as **separate** (see above). Otherwise, it is constant across conditions and can be taken out of the ![sum].

Then:

![Crc2p]

![Crcf]

![Crcg]


### c) Variability-based

Centrality estimates can be defined based on how variable the absolute count of restriction event is per unit fo measure (single/grouped-cutsites).

#### c.I) Variance (![v])

To estimate variance changes, we use the logarithm of its ratio.

![Cv2p]

![Cvf]

#### c.II) Fano factor (![ff])

In this case, we use the fano factor ![F] as a measure of variability.

![Fdef]

We focus on the ![DF] between increasing conditions:

![Cff2p]

![Cfff]

#### c.III) Coefficient of variation (![cv])

In this case, we use the coefficient of variation ![c_v] as a measure of variability.

![cvdef]

We focus on the ![Dcv] between increasing conditions:

![Ccv2p]

![Ccvf]

[Dcv]: http://chart.apis.google.com/chart?cht=tx&chl={\Delta}c_v
[c_v]: http://chart.apis.google.com/chart?cht=tx&chl=c_v
[DF]: http://chart.apis.google.com/chart?cht=tx&chl={\Delta}F
[F]: http://chart.apis.google.com/chart?cht=tx&chl=F
[y]: http://chart.apis.google.com/chart?cht=tx&chl=y
[x]: http://chart.apis.google.com/chart?cht=tx&chl=x
[2p]: http://chart.apis.google.com/chart?cht=tx&chl=2p
[f]: http://chart.apis.google.com/chart?cht=tx&chl=f
[g]: http://chart.apis.google.com/chart?cht=tx&chl=g
[p]: http://chart.apis.google.com/chart?cht=tx&chl=p
[w]: http://chart.apis.google.com/chart?cht=tx&chl=w
[cr]: http://chart.apis.google.com/chart?cht=tx&chl=cr
[rc]: http://chart.apis.google.com/chart?cht=tx&chl=rc
[v]: http://chart.apis.google.com/chart?cht=tx&chl=v
[ff]: http://chart.apis.google.com/chart?cht=tx&chl=ff
[cv]: http://chart.apis.google.com/chart?cht=tx&chl=cv
[NR]: http://chart.apis.google.com/chart?cht=tx&chl=N_R(w,D_i)
[Ns]: http://chart.apis.google.com/chart?cht=tx&chl=N_s
[Cxy]: http://chart.apis.google.com/chart?cht=tx&chl=C_{xy}
[D_1]: http://chart.apis.google.com/chart?cht=tx&chl=D_1
[D_n]: http://chart.apis.google.com/chart?cht=tx&chl=D_n
[D_i]: http://chart.apis.google.com/chart?cht=tx&chl=D_i
[D_i-1]: http://chart.apis.google.com/chart?cht=tx&chl=D_{i-1}
[irange]: http://chart.apis.google.com/chart?cht=tx&chl=i=[1;n]
[irange2]: http://chart.apis.google.com/chart?cht=tx&chl=i=[2;n]
[Cp2p]: http://chart.apis.google.com/chart?cht=tx&chl=C_{p2p}(w)=\frac{P(w,D_n)}{P(w,D_1)}
[Cpf]: http://chart.apis.google.com/chart?cht=tx&chl=C_{pf}(w)=\sum_{i=2}^n{\frac{P(w,D_i)}{P(w,D_1)}}=\frac{\sum_{i=2}^n{P(w,D_{i})}}{P(w,D_{1})}
[Cpg]: http://chart.apis.google.com/chart?cht=tx&chl=C_{pg}(w)=\sum_{i=2}^n{\frac{P(w,D_i)}{P(w,D_{i-1})}}
[PC]: http://chart.apis.google.com/chart?cht=tx&chl=P_{c}(w,D_i)=\left\{\begin{array}{cc}P(w,D_i)&\operatorname{if}i=1\\P(w,D_i)+P_{c}(w,D_{i-1})&\operatorname{if}1<i<=n\\\end{array}\right.
[Ccr2p]: http://chart.apis.google.com/chart?cht=tx&chl=C_{cr2p}(w)=\frac{P_c(w,D_n)}{P_c(w,D_1)}
[Ccrf]: http://chart.apis.google.com/chart?cht=tx&chl=C_{crf}(w)=\sum_{i=2}^n{\frac{P_c(w,D_i)}{P_c(w,D_1)}}=\frac{\sum_{i=2}^n{P_c(w,D_i)}}{P_c(w,D_1)}
[Ccrg]: http://chart.apis.google.com/chart?cht=tx&chl=C_{crg}(w)=\sum_{i=2}^n{\frac{P_c(w,D_i)}{P_c(w,D_{i-1})}}
[Pr]: http://chart.apis.google.com/chart?cht=tx&chl=P_{r}(w,D_i)=\left\{\begin{array}{cc}P(w,D_i)&\operatorname{if}i=1\\\frac{\sum_1^n{N_R(w,D_i)}}{\sum_1^n{\left[N_R(D_i){\cdot}N_s(w,D_i)\right]}}&\operatorname{if}1<i<=n\\\end{array}\right.
[Crc2p]: http://chart.apis.google.com/chart?cht=tx&chl=C_{rc2p}(w)=\frac{P_r(w,D_n)}{P_r(w,D_1)}
[Crcf]: http://chart.apis.google.com/chart?cht=tx&chl=C_{rcf}(w)=\sum_{i=2}^n{\frac{P_r(w,D_i)}{P_r(w,D_1)}}=\frac{\sum_{i=2}^n{P_r(w,D_i)}}{P_r(w,D_1)}
[Crcg]: http://chart.apis.google.com/chart?cht=tx&chl=C_{rcg}(w)=\sum_{i=2}^n{\frac{P_r(w,D_i)}{P_r(w,D_{i-1})}}
[Cv2p]: http://chart.apis.google.com/chart?cht=tx&chl=C_{v2p}(w)=\log{\left(\frac{V(w,D_n)}{V(w,D_1)}\right)}
[Cvf]: http://chart.apis.google.com/chart?cht=tx&chl=C_{vf}(w)=\sum_{i=1}^n{\left[\log{\left(\frac{V(w,D_i)}{V(w,D_1)}\right)}\right]}
[Fdef]: http://chart.apis.google.com/chart?cht=tx&chl=F(w,D_i)=\frac{V(w,D_i)}{E(w,D_i)}
[Cff2p]: http://chart.apis.google.com/chart?cht=tx&chl=C_{ff2p}(w)=F(w,D_n)-F(w,D_1)
[Cfff]: http://chart.apis.google.com/chart?cht=tx&chl=C_{fff}(w)=\sum_{i=2}^n{\left(F(w,D_i)-F(w,D_1)\right)}=\left(\sum_{i=2}^n{F(w,D_i)}\right)-(n-1){\cdot}F(w,D_1)
[cvdef]: http://chart.apis.google.com/chart?cht=tx&chl=c_v(w,D_i)=\frac{\sqrt{V(w,D_i)}}{E(w,D_i)}
[Ccv2p]: http://chart.apis.google.com/chart?cht=tx&chl=C_{cv2p}(w)=c_v(w,D_n)-c_v(w,D_1)
[Ccvf]: http://chart.apis.google.com/chart?cht=tx&chl=C_{cvf}(w)=\sum_{i=2}^n{\left(c_v(w,D_i)-c_v(w,D_1)\right)}=\left(\sum_{i=2}^n{c_v(w,D_i)}\right)-(n-1){\cdot}c_v(w,D_1)
[sum]: http://chart.apis.google.com/chart?cht=tx&chl=\sum