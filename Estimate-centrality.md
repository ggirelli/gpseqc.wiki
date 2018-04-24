### Estimate centrality

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Fugit sed saepe hic, neque animi, a et ipsum ab totam voluptate placeat adipisci omnis doloremque pariatur! Nihil laboriosam quidem optio, similique!

####  Binning

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Vitae aut voluptatibus, cum rem iste commodi temporibus in ut omnis distinctio fugit fuga natus, ipsam, laudantium iure nam aliquam perferendis illum.

####  Grouping

The centrality estimates described in (3) are based on the fact that GPSeq captures restriction events falling nearby a cutsite. Thus, during the analysis cutsites are grouped together if the sequencing depth is not high enough to reach a single-cutsite resolution (i.e., if the cutsites in a condition are not enough populated with reads). In this case, the unit of measure of GPSeq are not the single-cutsites, but the grouped sites instead.

Given a reachable resolution $$R$$ (in bp) at the current sequencing depth, we can group cutsites in non-overlapping $$R$$ bp regions. The formulas for a group are the same as for a genomic region; for example:

$$N_R(g, D_i) = \sum_{j=1}^{N_s(g, D_i)} { N_R(s_j, D_i) } $$

where $$s_i$$ is the $$i$$-th restricted cutsite in $$g$$. Also, a group $$g$$ containing $$k$$ cutsites, can be defined as a region:

$$g = \{ c, f_{s_1}, l_{s_k} \}$$

####  Normalization

As the digestion step is affected by both centrality and accessibility of the cutsite, the analysis needs to remove the influence of accessibility to provide a more accurate centrality estimate.

As restriction times higher than a few hours appear to produce similar rim profiles (from image data analysis), we assume that such *high* conditions represent a saturation scenario where the enzyme has explored the whole nuclear space and restricted cutsites based only on their accessibility.

Thus, the absolute number or the probability of restriction events can be normalized by dividing it by the probability of restriction in the ON condition.

Specifically, we set the over-night as last condition ($$D_n$$) and define the accessibility of a region as its probability of being digested over-night:

$$\operatorname{accessibility} = A(w) = P(w, D_n) = \frac {N_R(w, D_n)} {N_R(D_n) · N_s(w, D_n)} $$

Note that, if the normalization is applied, the last condition is excluded from further analysis and we consider as $$D_{n}$$ the previous condition.

####  Cutsite domains

For more details on the ways of considering different cutsites, check out the [Cutsite domain](Cutsite-domain) page.

####  Centrality metrics

For more details on the available centrality metrics, check out the [Centrality metrics](Centrality-metrics) page.