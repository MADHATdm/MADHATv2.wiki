The output files are formatted in the same manner as in MADHAT 1.0 (please see MADHAT 1.0's [Output Formatting](https://github.com/MADHATdm/MADHAT/wiki/Output-Format-and-Options#output-formatting)). The main structural difference between these output files and those of MADHAT 1.0 is that the `Nbound` columns in these MADHAT 2.0 output files are entirely filled with 0s as $N_{bound}$ bears no meaning in the MADHAT 2.0 analysis.

A given output file begins with a full copy of the contents of the set file used to create it (paired with a column of "#"s on the left side), followed by a line consisting solely of a "#", and finishing with the results proper. The "results proper" are formatted according to the following example:

    # #####################################################################################################################################################################
    # # Fermi_Pass8R3_239557417_681169985
    # ###################################################################################OUTPUT############################################################################
    # #Mass(GeV)   Spectrum       Beta      Nbound        PhiPP(cm^3 s^-1 GeV^-2)   +dPhiPP             -dPhiPP            sigv(cm^3 s^-1)        +dsigv             -dsigv
    10      0.873413671312204       0.95    0       2.78950378825983e-30    6.24252324351908e-30    2.06317390223044e-30    8.0268810953617e-27     1.79630484897165e-26    5.93684499083913e-27
    20      2.78866319448494        0.95    0       3.25684140414334e-30    7.28752103725554e-30    2.40903529938703e-30    1.17408731746723e-26    2.62714236398867e-26    8.68454260235966e-27
    50      7.77652266074309        0.95    0       3.48217946931722e-30    7.76185576353473e-30    2.57577649740197e-30    2.81349130364209e-26    6.27133491632215e-26    2.08114625895118e-26
    100     13.6097161539018        0.95    0       3.25001588522391e-30    7.38771139062332e-30    2.40636421653487e-30    6.00172753853789e-26    1.36427120561041e-25    4.44377593715499e-26
    200     21.0806469890758        0.95    0       2.7462175167122e-30     6.24905733801508e-30    2.03616497150158e-30    1.30963673441461e-25    2.98009716838661e-25    9.71021569769633e-26
    500     33.6607135299825        0.95    0       1.97689368454187e-30    4.38690069442934e-30    1.43735059998693e-30    3.69011469156936e-25    8.18868856203617e-25    2.68299130470285e-25

Please note that results for only the first 6 of the 9 masses included in `dmbb.dat` are shown.  
Column descriptions are as follows:
1. `Mass(GeV)`: dark matter particle mass in GeV
1. `Spectrum`: the annihilation spectrum integrated from 1-100 GeV
1. `Beta`: the target value of $\beta$
1. `Nbound`: relevant for MADHAT 1.0 but not for MADHAT 2.0
1. `PhiPP(cm^3 s^-1 GeV^-2)`: $\beta$-level confidence upper bound on $\Phi_{PP}$ in cm<sup>3</sup> s<sup>-1</sup> GeV<sup>-2</sup>
1. `+dPhiPP`: additive uncertainty for the $\beta$-level confidence upper bound on $\Phi_{PP}$ in the same units as in `PhiPP(cm^3 s^-1 GeV^-2)`)
1. `-dPhiPP`: subtractive uncertainty for the $\beta$-level confidence upper bound on $\Phi_{PP}$ in the same units as in `PhiPP(cm^3 s^-1 GeV^-2)`)
1. `sigv(cm^3 s^-1)`: $\beta$-level confidence upper bound on $(\sigma v)_0$ in cm<sup>3</sup> s<sup>-1</sup>
1. `+dsigv`: additive uncertainty for the $\beta$-level confidence upper bound on $(\sigma v)_0$ in the same units as in `sigv(cm^3 s^-1)`
1. `-dsigv`: subtractive uncertainty for the $\beta$-level confidence upper bound on $(\sigma v)_0$ in the same units as in `sigv(cm^3 s^-1)`

<!-- Learned how to make superscripts in Markdown from https://gist.github.com/bt5e/7507535#file-gistfile1-md and https://gist.githubusercontent.com/bt5e/7507535/raw/7eaa015130b2b8b2372e41f81cc5c1c6a1407972/gistfile1.md -->