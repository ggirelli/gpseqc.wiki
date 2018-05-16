### A ranking definition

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

### Kendall tau (K)

...

### Kendall tau weighted (Kw)

...

### Earth Mover's Distance (EMD)

...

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