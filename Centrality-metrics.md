It is also important to notice that our aim is to produce an *estimate*, not a *metric*. A metric has to have specific mathematical characteristics that are not in the scope of the current study. The estimates detailed in (3) can be seen as an approximated distance of a genomic region from the nucleus center, but do not provide information on inter-region distances.

Different approaches can be used to estimate centrality by analyzing GPSeq sequencing data (3.b-c) and combining the conditions of an experiment (3.a).

In this section, we note a centrality estimate as $$C_{xy}$$, where $$x$$ provides the estimate type and $$y$$ provides the way of combining multiple conditions.

### 3.a Combining multiple conditions in one estimate

As previously stated, a GPSeq experiment is an ensemble of multiple digestion conditions. Thus, a centrality estimate should make use of the data coming from multiple conditions to approximate a region's position in a more accurate way. We envision three different approaches for combining multiple conditions in one estimate:

1. The **two-points** ($$2p$$) approach takes into account only first $$D_1$$ and last $$D_n$$ condition.
2. The **fixed** ($$f$$) approach compares each condition $$D_i$$ with the first $$D_1$$ ($$i = [1; n]$$).
3. The **global** ($$g$$) approach compares each condition $$D_{i}$$ with the previous $$D_{i-1}$$ ($$i = [2; n]$$).

### 3.b Probability-based

Centrality estimates can be defined based on the restriction probability as defined in (2.a) or with small variation.

#### 3.b.I Probability of restriction ($$p$$)

Reasoning that a central chromosome should have more reads in higher conditions compared to the initial one, we can estimate centrality of the region $$w$$ as the ratio betwen the probability of restriction of two conditions.

$$C_{p2p}(w) = \frac{P(w, D_n)}{P(w, D_1)}$$

$$C_{pf}(w) = \sum_{i=2}^n{ \frac{P(w, D_i)}{P(w, D_1)} } = \frac{ \sum_{i=2}^n{P(w, D_{i})} }{P(w, D_{1})}$$

$$C_{pg}(w) = \sum_{i=2}^n{ \frac{P(w, D_i)}{P(w, D_{i-1})} }$$

#### 3.b.II Cumulative probability of restriction ($$cr$$)

Given the variety of behaviours that $$N_R(w, D_i)$$ can assume at increasing condition, we define the same measure as before on the cumulative probability.

We define the cumulative probability as:

$$
P_{c}(w, D_i) = \left\{\begin{array}{cc}
    P(w, D_i) & \operatorname{if} i=1 \\
    P(w, D_i) + P_{c}(w, D_{i - 1}) & \operatorname{if} 1 < i <= n \\
\end{array}\right.
$$

Then:

$$C_{cr2p}(w) = \frac{P_c(w, D_n)}{P_c(w, D_1)}$$

$$C_{crf}(w) = \sum_{i=2}^n{ \frac{P_c(w, D_i)}{P_c(w, D_1)} } = \frac{ \sum_{i=2}^n{P_c(w, D_i)} }{ P_c(w, D_1) }$$

$$C_{crg}(w) = \sum_{i=2}^n{ \frac{P_c(w, D_i)}{P_c(w, D_{i-1})} }$$

#### 3.b.IV Ratio of cumulative restriction counts ($$rc$$)

Another way to define the cumulative probability is to use the ratio of the cumulative restriction counts in a region, across condition, over the sum of the total number of reads in those conditions.

We define the cumulative probability as:

$$
P_{r}(w, D_i) = \left\{\begin{array}{cc}
    P(w, D_i) & \operatorname{if} i=1 \\
   \frac{\sum_1^n{N_R(w, D_i)}}{\sum_1^n{\left[N_R(D_i) · N_s(w, D_i)\right]}} & \operatorname{if} 1 < i <= n \\
\end{array}\right.
$$

Note that $$N_s$$ depends on the condition $$D_i$$ only when the cutsite domain is considered as **separate** (see above). Otherwise, it is constant across conditions and can be taken out of the $$\sum$$.

Then:

$$C_{rc2p}(w) = \frac{P_r(w, D_n)}{P_r(w, D_1)}$$

$$C_{rcf}(w) = \sum_{i=2}^n{\frac{P_r(w, D_i)}{P_r(w, D_1)}} = \frac{\sum_{i=2}^n{P_r(w, D_i)}}{P_r(w, D_1)}$$

$$C_{rcg}(w) = \sum_{i=2}^n{ \frac{P_r(w, D_i)}{P_r(w, D_{i-1})} }$$


### 3.c Variability-based

Centrality estimates can be defined based on how variable the absolute count of restriction event is per unit fo measure (single/grouped-cutsites).

#### 3.c.I Variance ($$v$$)

To estimate variance changes, we use the logarithm of its ratio.

$$C_{v2p}(w) = \log{\left(\frac{V(w, D_n)}{V(w, D_1)}\right)}$$

$$C_{vf}(w) = \sum_{i=1}^n{\left[\log{\left(\frac{V(w, D_i)}{V(w, D_1)}\right)}\right]}$$

#### 3.c.II Fano factor ($$ff$$)

In this case, we use the fano factor $$F$$ as a measure of variability.

$$F(w, D_i) = \frac{V(w, D_i)}{E(w, D_i)}$$

We focus on the $$\Delta F$$ between increasing conditions:

$$C_{ff2p}(w) = F(w, D_n) - F(w, D_1)$$

$$C_{fff}(w) = \sum_{i=2}^n{\left(F(w, D_i) - F(w, D_1)\right)} = \left(\sum_{i=2}^n{F(w, D_i)}\right) - (n-1) · F(w, D_1)$$

#### 3.c.III Coefficient of variation ($$cv$$)

In this case, we use the coefficient of variation $$c_v$$ as a measure of variability.

$$c_v(w, D_i) = \frac{\sqrt{V(w, D_i)}}{E(w, D_i)}$$

We focus on the $$\Delta c_v$$ between increasing conditions:

$$C_{cv2p}(w) = c_v(w, D_n) - c_v(w, D_1)$$

$$C_{cvf}(w) = \sum_{i=2}^n{\left(c_v(w, D_i) - c_v(w, D_1)\right)} = \left(\sum_{i=2}^n{c_v(w, D_i)}\right) - (n-1) · c_v(w, D_1)$$
