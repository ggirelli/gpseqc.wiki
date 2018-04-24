## Distances

### Kendall tau

#### Definition #1

![Ktdef1]

Where:

* ![taux] is the ![x]-th ranking.
* ![tauxi] is the rank of element ![i] in ranking ![x]

In this case:

![ktrange1]

Where:

* ![n] is the ranking size.
* ![ncombs] is the number of order-independent combinations.

#### Definition #2

![Ktdef2]

Where ![P] is the set of unordered pairs of distinc elemts in ![tau1] and ![tau2], and:

![Kdef1]

### Kendall tau weighted

#### Definition #1

![Kwdef1]

Where ![tauxvi] is the value of ![i] in ranking ![x], opposed to its index ![tauxi].

Thus:

![ktrange2]

This formulation is invariant when multiplying the ranks for a constant, while it is affected by summing a constant to the ranks.

**OBS! This weighting method does not work when there are ![0] values in the ranking. Also switching to a ![max] normalization would not fix the issues.**

#### Definition #2

This formulation is invariant when summing the ranks to a constant, while it is affected by multiplying them for a constant. Also, When there are ![0] values in the ranks the distance can still be calculated, by switching to a normal Kendall tau when all the values are the same.

Let's define the sum of the absolute value of the pair-wise difference of rank ![x] as:

![Dndef]

![DNdef]

Then, we can use it for normalizing:

![Kwdef2]

Thus:

![ktrange3]

## How to interpret the output of gpseqc_compare

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Temporibus velit corporis quo explicabo impedit ut ducimus molestias et ipsum aliquam at, distinctio beatae quod, in nisi neque doloremque. Asperiores, nulla.

[tauxvi]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_x^v(i)
[P]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbb{P}
[max]: http://chart.apis.google.com/chart?cht=tx&chl=\max
[x]: http://chart.apis.google.com/chart?cht=tx&chl=x
[0]: http://chart.apis.google.com/chart?cht=tx&chl=0
[i]: http://chart.apis.google.com/chart?cht=tx&chl=i
[n]: http://chart.apis.google.com/chart?cht=tx&chl=n
[tau1]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_1
[tau2]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_2
[taux]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_x
[tauxi]: http://chart.apis.google.com/chart?cht=tx&chl=\tau_x(i)
[Ktdef1]: http://chart.apis.google.com/chart?cht=tx&chl=K(\tau_1,\tau_2)=|\left\{(i,j):i<j,(\tau_1(i)<\tau_1(j)\wedge\tau_2(i)>\tau_2(j))\vee(\tau_1(i)>\tau_1(j)\wedge\tau_2(i)<\tau_2(j))\right\}|
[ktrange1]: http://chart.apis.google.com/chart?cht=tx&chl=0\leqK(\tau_1,\tau_2)\leq\frac{n{\cdot}(n-1)}{2}
[ncombs]: http://chart.apis.google.com/chart?cht=tx&chl=(n{\cdot}(n-1))/2
[Ktdef2]: http://chart.apis.google.com/chart?cht=tx&chl=K(\tau_1,\tau_2)=\sum_{\{i,j\}\in\mathbb{P}}\left[{\overline{K}_{i,j}(\tau_1,\tau_2)\cdot}\right]
[Kdef1]: http://chart.apis.google.com/chart?cht=tx&chl=\overline{K}_{i,j}(\tau_1,\tau_2)=\left\{\begin{array}{cc}1&\operatorname{if\quad}(\tau_1(i)<\tau_1(j)\wedge\tau_2(i)>\tau_2(j))\vee(\tau_1(i)>\tau_1(j)\wedge\tau_2(i)<\tau_2(j))\\0&\operatorname{if\quad}(\tau_1(i)<\tau_1(j)\wedge\tau_2(i)<\tau_2(j))\vee(\tau_1(i)>\tau_1(j)\wedge\tau_2(i)>\tau_2(j))\\\end{array}\right.
[Kwdef1]: http://chart.apis.google.com/chart?cht=tx&chl=K_w(\tau_1,\tau_2)=\sum_{\{i,j\}\in\mathbb{P}}\left[{\overline{K}_{i,j}(\tau_1,\tau_2){\cdot}\frac{\sum_{x=1}^2\left(\frac{|\tau_x^v(i)-\tau_x^v(j)|}{\min{(\tau_x^v(i),\tau_x^v(j))}}\right)}{2}}\right]
[ktrange2]: http://chart.apis.google.com/chart?cht=tx&chl=0{\leq}K_w\leq\frac{1}{2}\sum_{\{i,j\}\in\mathbb{P}}\left[{\sum_{x=1}^2\left(\frac{|\tau_x^v(i)-\tau_x^v(j)|}{\min{(\tau_x^v(i),\tau_x^v(j))}}\right)}\right]
[Dndef]: http://chart.apis.google.com/chart?cht=tx&chl=D_n(x)=\sum_{\{i,j\}\in\mathbb{P}}{|\tau_x^v(i)-\tau_x^v(j)|}
[DNdef]: http://chart.apis.google.com/chart?cht=tx&chl=D_N(x)=\left\{\begin{array}{cc}1&\operatorname{if\quad}D_n(x)=0\\D_n(x)&\operatorname{if\quad}D_n(x)\ne0\\\end{array}\right.
[Kwdef2]: http://chart.apis.google.com/chart?cht=tx&chl=K_w(\tau_1,\tau_2)=\frac{1}{2}{\cdot}\sum_{\{i,j\}\in\mathbb{P}}\left[{\overline{K}_{i,j}(\tau_1,\tau_2){\cdot}\sum_{x=1}^2\left(\frac{|\tau_x^v(i)-\tau_x^v(j)|}{D_N(x)}\right)}\right]
[ktrange3]: http://chart.apis.google.com/chart?cht=tx&chl=0{\leq}K_w\leq\frac{1}{2}\sum_{\{i,j\}\in\mathbb{P}}\left[{\frac{|\tau_1^v(i)-\tau_1^v(j)|}{D_N(1)}-\frac{|\tau_2^v(i)\tau_2^v(j)|}{D_N(2)}}\right]

http://chart.apis.google.com/chart?cht=tx&chl=