## A ranking definition

Let ![tau] be the ranking of ![N] weighted elements:

![tau_def]

* ![l_i] is the label of the ![i]-th item in ![tau]
* ![w_i] is the weighte of the ![i]-th item in ![tau]
* ![iIN] indicates that ![tau] has ![N] elements
* ![w_order] indicates that the rank is based on the elements weight, and ties are allowed
* ![l_unique] indicates that each label ![l] can be present only once in ![tau]

Then:

* Let ![Ifun] be the index of label ![l] in ![tau], such that ![Ifun_eq].  
Thus ![tau_alt_def].
* Let ![Lfun] denote the set of labels in ![tau]: ![Lfun_eq],  
and ![L_i_fun] denote the ![i]-th label in rank ![tau].
* Let ![Wfun] denote the set of weights in ![tau]: ![Wfun_eq],  
and ![W_i_fun] denote the ![i]-th weight in rank ![tau].

## Distance between rankings

A distance ![d] between two ranking ![tau1] and ![tau2], respectively of ![N_1] and ![N_2] elements, can be calculated only when all the labels of one rank are ranked in the other:

![d_exists]

In this case, ![eq_size].

### Kendall tau (![K]): consider only the order

The Kendall tau distanc<sup>1</sup> ![K] indicates the number of swaps need to convert ![tau_1] in ![tau_2].

![Kdef]

Where:

![Kbar_def]

### Weighted Kendall tau (![Kw]): consider the weights

While ![K] considers only the order (i.e., counts the swaps), ![Kw] takes into account the difference in weight of the swapped elements.

This formulation is invariant when summing the ranks to a constant (shifting), while it is affected by multiplying them for a constant (scaling). Also, it is not affected by the presence of ![0] s in the ranks.

Let's define the sum of the absolute value of the pair-wise difference of rank ![tau] as:

![Dn_def]

Then, we can use it for normalizing:

![Kw_def]

Also, given that:

![range_demo_1]

![range_demo_2]

![range_demo_3]

Then:

![Kw_range]

Please, note that if ![no_weight_diff], then the weight difference will always be null ![no_weight_diff_2] and so the calculated distance ![Kw_null]. In such cases, please use the normal Kendall tau distance (![K]) instead of the weighted one.

The sum of the absolute value of the pair-wise difference of rank ![tau] can also be defined based the distance of adjacent elements:

![Dn_adjacent]

Which recapitulates how each possible swap is considered only once, **WHILE** the distance between adjacent items is considered more (higher weight) for central items than for extreme ones.

### Earth Mover's Distance (EMD)

Another way to take into account both weights and order is to use the Earth Mover's Distance<sup>2</sup>. EMD is provided in `gpseqc_compare` via the [`pyEMD`](https://pypi.org/project/pyemd/#description) package.

## References

<sup>1</sup>: Chan, Timothy M., and Mihai Pătraşcu. "Counting inversions, offline orthogonal range counting, and related problems." Proceedings of the twenty-first annual ACM-SIAM symposium on Discrete Algorithms. Society for Industrial and Applied Mathematics, 2010.  
<sup>2</sup>: Rubner, Yossi, and Carlo Tomasi. "The earth mover’s distance." Perceptual Metrics for Image Database Navigation. Springer, Boston, MA, 2001. 13-28.

[N]: http://chart.apis.google.com/chart?cht=tx&chl=N
[tau]: http://chart.apis.google.com/chart?cht=tx&chl=\tau
[l_i]: http://chart.apis.google.com/chart?cht=tx&chl=l_i
[w_i]: http://chart.apis.google.com/chart?cht=tx&chl=w_i
[i]: http://chart.apis.google.com/chart?cht=tx&chl=i
[l]: http://chart.apis.google.com/chart?cht=tx&chl=l
[tau_def]: http://chart.apis.google.com/chart?cht=tx&chl=\tau=\left\{(l_i,w_i)\mid{i}\in[1;N]\wedge{w_i}\ge{w_{i-1}}\wedge{l_i}\ne{l_j}\forall{i,j}\in[1;N]\right\}
[iIN]: http://chart.apis.google.com/chart?cht=tx&chl=i\in[1;N]
[w_order]: http://chart.apis.google.com/chart?cht=tx&chl=w_i\ge{w_{i-1}}
[l_unique]: http://chart.apis.google.com/chart?cht=tx&chl=l_i\ne{l_j}\forall{i,j}\in[1;N]
[Ifun]: http://chart.apis.google.com/chart?cht=tx&chl=I(l,\tau)
[Ifun_eq]: http://chart.apis.google.com/chart?cht=tx&chl=I(l_i,\tau)=i
[tau_alt_def]: http://chart.apis.google.com/chart?cht=tx&chl=\tau=\left\{(l_i,w_i)\right\}=\left\{(l_i,w_{I(l_i,\tau)})\right\}
[Lfun]: http://chart.apis.google.com/chart?cht=tx&chl=L(\tau)
[Lfun_eq]: http://chart.apis.google.com/chart?cht=tx&chl=L(\tau)=\left\{l_i\mid{i}\in[1;N]\right\}
[L_i_fun]: http://chart.apis.google.com/chart?cht=tx&chl=L_i(\tau)
[Wfun]: http://chart.apis.google.com/chart?cht=tx&chl=W(\tau)
[Wfun_eq]: http://chart.apis.google.com/chart?cht=tx&chl=W(\tau)=\left\{w_i\mid{i}\in[1;N]\right\}
[W_i_fun]: http://chart.apis.google.com/chart?cht=tx&chl=W_i(\tau)
[d]: http://chart.apis.google.com/chart?cht=tx&chl=d
[tau1]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_1
[tau2]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_2
[N_1]: http://chart.apis.google.com/chart?cht=tx&chl=N_1
[N_2]: http://chart.apis.google.com/chart?cht=tx&chl=N_2
[d_exists]: http://chart.apis.google.com/chart?cht=tx&chl=\exists{d(\tau_1,\tau_2)}\Leftrightarrow{L(\tau_1)}\cap{L(\tau_2)}=L(\tau_1)\cup{L(\tau_2)}
[eq_size]: http://chart.apis.google.com/chart?cht=tx&chl=N_1=N_2
[K]: http://chart.apis.google.com/chart?cht=tx&chl=K
[Kw]: http://chart.apis.google.com/chart?cht=tx&chl=K_W
[Kdef]: http://chart.apis.google.com/chart?cht=tx&chl=K(\tau_1,\tau_2)=\sum_{i=1}^{N_1-1}{\sum_{j=i+1}^{N_1}\left[{\overline{K}_{i,j}(\tau_1,\tau_2)}\right]}
[Kbar_def]: http://mathurl.com/ydfhqryw.png
[0]: http://chart.apis.google.com/chart?cht=tx&chl=0
[Dn_def]: http://chart.apis.google.com/chart?cht=tx&chl=D_n(\tau)=\sum_{i=1}^{N-1}\sum_{j=i+1}^{N}{\mid{W_j}(\tau)-W_i(\tau)\mid}
[Kw_def]: http://mathurl.com/yd8pyuac.png
[range_demo_1]: http://mathurl.com/y7f57qhm.png
[range_demo_2]: http://mathurl.com/y7jnwmhb.png
[range_demo_3]: http://mathurl.com/y927c5q6.png
[Kw_range]: http://chart.apis.google.com/chart?cht=tx&chl=0\leq{K_W}\leq{1}
[no_weight_diff]: http://chart.apis.google.com/chart?cht=tx&chl=D_n(\tau_1)=0\vee{D_n(\tau_2)}=0
[no_weight_diff_2]: http://chart.apis.google.com/chart?cht=tx&chl=\left\(W_i-W_j=0\forall{i,j}\in[1;N]\right\)
[Kw_null]: http://chart.apis.google.com/chart?cht=tx&chl=\left\(K_W(\tau_1,\tau_2)=0\right\)
[Dn_adjacent]: http://mathurl.com/y767u3vf.png
