## Dwarf Set Files
The dwarfset.dat files are formatted in the same manner as in MADHATv1 (please see [MADHATv1's Input Files and Formatting page](https://github.com/MADHATdm/MADHAT/wiki/Input-Files-and-Formatting)). Set 0 (file `set0.dat`) contains the dwarfs with the following ID numbers (please see [Dwarf ID Numbers](https://github.com/MADHATdm/MADHATv2/wiki/Dwarf-ID-Numbers) for the dwarfs' ID number assignments): 1-6, 8-9, 11, 13-29, 31-38, 40-42, 44-46, 48-56, 58, 64, 76, and 86. Set 0 with Carina III (file `set0wcariii.dat`) includes all of `set0.dat`'s dwarfs along with Carina III (ID number: 10). Set 0 with Ursa Major III (file `set0wumiii.dat`) includes all of `set0.dat`'s dwarfs along with Ursa Major III (ID number: 93).

## Model Files
The model files are formatted according to the following example:

    ############################################################
    # MADHAT (Model-Agnostic Dark Halo Analysis Tool)
    # Dark Matter Model File: dmbb.dat
    # Ref: P. Ciafaloni et al. [arXiv:1009.0224]; M. Cirelli et al. [arXiv:1012.4515]
    #
    # Column 1: mass - DM mass in GeV
    # Column 2: spectrum - photon energy spectrum integrated from 1 to 100 GeV
    # Columns 3-18: bin fractions - fractions of integrated energy spectrum contained in 
    8bpd energy bins in order of increasing energy
    ############################################################
    10      0.8734      0.5029      0.2781      0.1349   
    20      2.7887      0.3787      0.2674      0.1713
    50      7.7765      0.2575      0.2183      0.1752
    100     13.6097     0.2009      0.1793      0.1567
    200     21.0806     0.1520      0.1480      0.1396
    500     33.6607     0.1153      0.1138      0.1109 

Please note that, for the sake of visual clarity, only the first 3 of the 16 8bpd energy bin fractions and only the first 6 of the 9 masses included in `dmbb.dat` are shown. Also, the integrated photon spectrum values and bin fraction values are rounded to the 4<sup>th</sup> decimal place relative to their values in the actual `dmbb.dat`.