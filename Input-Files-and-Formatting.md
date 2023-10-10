The dwarfset.dat files are formatted in the same manner as in MADHAT 1.0 (please see [MADHAT 1.0's Input Files and Formatting page](https://github.com/MADHATdm/MADHAT/wiki/Input-Files-and-Formatting)). The file `set0.dat` contains every dwarf listed in [Dwarf ID Numbers](https://github.com/MADHATdm/MADHATv2/wiki/Dwarf-ID-Numbers) besides Carina III while `set0wcariii.dat` does in fact include every dwarf listed in [Dwarf ID Numbers](https://github.com/MADHATdm/MADHATv2/wiki/Dwarf-ID-Numbers).

The model files are formatted according to the following example:

    ############################################################
    # MADHAT (Model-Agnostic Dark Halo Analysis Tool) 
    # Dark Matter Model File: dmtest (b bbar from PPPC4DMID)
    # Ref: M. Cirelli et al. 
    [arXiv:1012.4515]; P. Ciafaloni et al. [arXiv:1009.0224]
    #
    # mass: DM mass in GeV
    # spectrum: photon energy spectrum integrated from 1 to 100 GeV
    # bin fractions: fractions of integrated energy spectrum contained in 
    each energy bin
    ###########################################################
    # mass (GeV)   spectrum (1-100 GeV)   bin fractions
    10      0.8734      0.5029      0.2781      0.1349   
    20      2.7887      0.3787      0.2674      0.1713
    50      7.7765      0.2575      0.2183      0.1752
    100     13.6097     0.2009      0.1793      0.1567
    200     21.0806     0.1520      0.1480      0.1396
    500     33.6607     0.1153      0.1138      0.1109 