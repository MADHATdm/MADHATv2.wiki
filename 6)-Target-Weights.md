MADHATv2 includes the option to optimally weight the photons. 

## Optimal Weights
When using optimal weights, following the logic laid out in A. Geringer-Sameth, S. M. Koushiappas, and M. G. Walker (2015)<sup>*</sup>, we weight a given photon by how likely it is to be from dark matter vs from some background source. To be particular, these optimal weights are the expected dark matter signal counts $`\overline{N}^S_{i,j}`$ (each is equal to the product of the particle physics factor $`\Phi_{PP}`$, the corresponding exposure $`(A_{eff}T)_i`$, the corresponding J-factor $`J_i`$, and the corresponding energy bin fraction $`F_j`$) divided by the expected background counts $`\overline{N}^B_{i,j}`$ for each photon's dwarf of origin and energy bin, with some factor constant $`C`$ across the weights (as the expected dark matter signal count depends upon $\Phi_{PP}$, a bound upon which is a result of the analysis):

$`w_{i,j} = \frac{\overline{N}^S_{i,j}}{\overline{N}^B_{i,j}} = \frac{\Phi_{PP} (A_{eff}T)_i J_i F_j}{\overline{N}^B_{i,j}} \Rightarrow C\frac{(A_{eff}T)_i J_i F_j}{\overline{N}^B_{i,j}}`$. <!-- Thank you to nschloe on https://github.com/orgs/community/discussions/16993 for helping me figure out a solution to my parentheses issue and https://www.overleaf.com/learn/latex/List_of_Greek_letters_and_math_symbols#Arrows for arrow syntax! -->

The `weighting_type_flag` should be set to `1` in line 16 to use this weighting scheme.

## Custom Weights
One can also assign custom weights to targets. In this scenario, the `weighting_type_flag` parameter should be set to `0` in line 16, and the desired weights should be given in line 17 as the value of the `weights_original` parameter in the form of an array of shape (number of targets, number of energy bins).

&nbsp;  

*: A. Geringer-Sameth, S. M. Koushiappas and M. G. Walker, “Comprehensive search for dark matter annihilation in dwarf galaxies,” Phys. Rev. D **91**, no.8, 083535 (2015) doi:10.1103/PhysRevD.91.083535 [arXiv:1410.2242 [astro-ph.CO]]

<!-- Learned how to make superscripts in Markdown from https://gist.github.com/bt5e/7507535#file-gistfile1-md and https://gist.githubusercontent.com/bt5e/7507535/raw/7eaa015130b2b8b2372e41f81cc5c1c6a1407972/gistfile1.md -->

<!-- Learned how to bold text in Markdown from https://github.com/mattcone/markdown-guide/blob/master/_basic-syntax/bold.md#:~:text=To%20bold%20text%2C%20add%20two,without%20spaces%20around%20the%20letters.&text=I%20just%20love%20**bold%20text**. -->