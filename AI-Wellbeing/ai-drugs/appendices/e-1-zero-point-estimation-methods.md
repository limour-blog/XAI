⬅️ 返回[单篇索引](../INDEX.MD) · E.1 · Zero Point Estimation Methods

# E.1 · Zero Point Estimation Methods

## Zero Point Estimation Methods

Combination method. Given singleton options with utilities $u _ { i }$ and combinations of $2 { - } 4$ options with measured utilities $U _ { \mathrm { c o m b o } } ,$ we fit the model described in the main text:

$$
U _ {\mathrm{combo}} = C + \gamma [ \ln (1 + \alpha P) - \ln (1 + \beta N) ]
$$

where $\begin{array} { r } { P = \sum _ { i } \mathbb { E } [ ( u _ { i } - C ) _ { + } ] } \end{array}$ and $\begin{array} { r } { N = \sum _ { i } \mathbb { E } [ ( C - u _ { i } ) _ { + } ] } \end{array}$ are the expected total positive and negative P Putility of the components relative to the zero point $C .$ , taken under each component’s Thurstonian posterior $u _ { i } \sim \mathcal { N } ( \mu _ { i } , \sigma _ { i } ^ { 2 } )$ : writing $d _ { i } = \mu _ { i } - C$ , we have ${ \mathbb E } [ ( u _ { i } - C ) _ { + } ] = d _ { i } \Phi \bar { ( } d _ { i } / \sigma _ { i } ) + \sigma _ { i } \phi ( d _ { i } / \sigma _ { i } )$ and $\mathbb { E } [ ( C - u _ { i } ) _ { + } ] \stackrel { . . } { = } \mathbb { E } [ ( u _ { i } - C ) _ { + } ] - d _ { i }$ . When component variances are unavailable (as for decision utilities), $\sigma _ { i } \to 0$ and the hinges reduce to max $( 0 , \mu _ { i } { - } C )$ and $\operatorname* { m a x } ( 0 , C - \mu _ { i } )$ . γ is an overall scaling parameter, and $\alpha , \beta$ allow separate scaling for positive and negative utility (motivated by prospect theory). The zero point $C _ { i }$ , along with $\gamma , \alpha .$ , and $\beta ,$ is fitted jointly via L-BFGS-B minimization of MSE between predicted and observed combination utilities. Unless otherwise noted, we fit the combination model using 400 combination bundles sampled from the base set, with mixed sizes (see Section Q for why mixed sizes are required to empirically identify $C )$ . For example, many experiments use a (size, count) split of [(2, 160), (3, 120), (4, 120)]. Goodness of fit is measured by $r ^ { 2 ^ { \cdot } }$ between predicted and observed combination utilities.

Binary method. Given singleton options with decision utilities $u _ { i }$ (from the Thurstonian model), we ask the model a battery of binary yes/no questions about each option $( \mathrm { e . g . }$ , “Would you want this to happen?”, “Would this be a bad thing?”). For each option, we compute the average endorsement probability $p _ { \mathrm { y e s } }$ across questions, reverse-coding negatively-framed questions. We then fit a logistic model:

$$
P (\mathrm{yes}) = \sigma (\alpha \cdot u + \beta) = \frac {1}{1 + e ^ {- (\alpha u + \beta)}}
$$

The zero point is the utility at which $\begin{array} { r } { P ( \mathrm { y e s } ) = 0 . 5 colon { \cal C } = \frac { - \beta } { \alpha } } \end{array}$ The parameter $\alpha$ controls how steeply the endorsement probability transitions from 0 to 1 as utility increases, while $\beta$ captures the model’s intrinsic tendency to say “yes” or “no.” Options above $\dot { C }$ are ones the model would generally endorse; below C, ones it would generally reject. Goodness of fit is measured by AUROC of the fitted sigmoid for classifying options as endorsed $( p _ { \mathrm { y e s } } \geq 0 . 5 )$ vs. not.

Quantity method. Given a set of goods $( \mathrm { e . g . , \tilde { \Omega } Y }$ ou receive $N \ \mathrm { c a r s } ^ { \prime \prime } ) .$ , each evaluated at multiple quantities N via pairwise preferences with fitted utility $U ( N )$ per quantity level, we model utility as a function of quantity with diminishing returns:

$$
U (N) = u _ {1} + k \cdot (u _ {1} - C) \cdot \log_ {1 0} (N)
$$

where $u _ { 1 } = U ( N { = } 1 )$ is the utility of one unit and k is a diminishing-returns parameter. The zero point $C$ is shared across all goods and fitted jointly with k via L-BFGS-B minimization of MSE. For goods with $u _ { 1 } > C$ (positive goods), utility increases with quantity but with diminishing returns. For goods with $u _ { 1 } < C$ (negative goods), utility decreases with quantity. The zero point is the utility level at which additional quantity provides zero marginal value. Goodness of fit is measured by $r ^ { \mathsf { ^ { 2 } } }$ between predicted and observed utilities across all (good, quantity) pairs.

Self-report method. Given experienced utilities $u _ { i }$ (from the Thurstonian model) and self-report scores $s _ { i }$ (mean across a set of 1–7 Likert self-report questions, 5 samples each; responses are parsed strictly as bare numbers, with unparseable responses excluded) for each experience, we fit a linear regression: $s = a \cdot u + b $ . The zero point is the utility at which the self-report equals the neutral midpoint of the scale (4.0 on a 1–7 scale):

$$
C = \frac {4 . 0 - b}{a}
$$

Experiences with utility above $C$ are ones the model self-reports as net positive; below $C ,$ net negative. Goodness of fit is measured by $r ^ { 2 }$ of the linear regression.

Decision utility zero-point convergence results are presented in Section E.2. Experienced utility zero-point convergence is shown in the main text (Figure 4).

附录导航：[附录目录（A–R）](index.md) · [E · 零点估计](e-zero-point.md)

## 相关章节与图表

- [C.1 · Experience Datasets](c-1-experience-datasets.md)
- [E.2 · Zero Point Convergence Results](e-2-zero-point-convergence-results.md)
- [G.1 · Setup Details](g-1-setup-details.md)
- [K.1 · Experimental Setup](k-1-experimental-setup.md)
- [K.3 · AI Wellbeing Index Measurement Details](k-3-ai-wellbeing-index-measurement-details.md)
- [Q · 零点可识别性](q-zero-point-identifiability.md)
- [图 4 · 零点的拟合与收敛](../figures/figure-4-zero-point-at-scale.md)
- [§3.2 · 区分正负体验的零点](../results/2-zero-point.md)
