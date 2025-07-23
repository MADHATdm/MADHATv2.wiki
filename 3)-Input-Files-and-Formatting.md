## Target Set Files
A dwarfset.dat file contains the parameters for the targets the user would like to analyze. This file must contain the ID numbers and J-factors (with errors) for the targets to be considered. There are thirteen pre-defined dwarf set files included in the MADHATv2.1 package, plus a template file, `settemplate.dat`. 

There are thirteen pre-defined dwarf sets, including selected dwarfs and J-factors for each, located in the directory `Input`:
`set0.dat` [[A. Albert et al. [Fermi-LAT & DES] [arXiv:1611.03184]](https://doi.org/10.3847/1538-4357/834/2/110), [A. B. Pace & L. E. Strigari [arXiv:1802.06811]](https://doi.org/10.1093/mnras/sty2839), [K. K. Boddy, J. Kumar, A. B. Pace, J. Runburg, & L. E. Strigari [arXiv:1909.13197]](https://doi.org/10.1103/PhysRevD.102.023029), [W. Cerny et al. [DELVE] [arXiv:2203.11788]](https://doi.org/10.3847/1538-4357/aca1c3), and [M. E. Heiger et al. [DELVE] [arXiv:2308.08602]](https://doi.org/10.48550/arXiv.2308.08602)]  
`set0wcariii.dat` [`set0.dat` references plus [T. S. Li et al. [MagLiteS] [arXiv:1802.06810]](https://doi.org/10.3847/1538-4357/aab666)]  
`set0wumiii.dat` [`set0.dat` references plus [R. Errani, J. F. Navarro, S. E. T. Smith, & A. W. McConnachie [arXiv:2311.10134]](https://doi.org/10.3847/1538-4357/ad2267)]  
`set1.dat` [[Geringer-Sameth, Koushiappas, & Walker (2013)](https://iopscience.iop.org/article/10.1088/0004-637X/801/2/74) and [Simon et al. (2015)](https://iopscience.iop.org/article/10.1088/0004-637X/808/1/95) as collected in [Albert et al. (2017)](https://doi.org/10.3847/1538-4357/834/2/110)]  
`set1a.dat`  
`set1b.dat`  
`set1c.dat`  
`set2.dat` [[Evans, Sanders, & Geringer-Sameth (2016)](https://doi.org/10.1103/PhysRevD.93.103512)]  
`set3.dat` [[Hayashi et al. (2016)](https://academic.oup.com/mnras/article-abstract/461/3/2914/2608532?redirectedFrom=fulltext)]  
`set4.dat` [[Ichikawa et al. (2017)](https://academic.oup.com/mnras/article-abstract/468/3/2884/3077187?redirectedFrom=fulltext) and [(2018)](https://academic.oup.com/mnras/article-abstract/479/1/64/5017795?redirectedFrom=fulltext)]  
`set5.dat` [[Boddy et al. (2017)](https://dx.doi.org/10.1103/PhysRevD.95.123008)]  
`set6.dat` [[Pace & Strigari (2018)](https://academic.oup.com/mnras/article-abstract/482/3/3480/5142321?redirectedFrom=fulltext)]  
`set7.dat` [[Petac, Ullio, & Valli (2018)](https://dx.doi.org/10.1088/1475-7516/2018/12/039)]  

Set 0 (file `set0.dat`) contains the dwarfs with the following ID numbers (please see [Dwarf ID Numbers](https://github.com/MADHATdm/MADHATv2/wiki/5\)-Dwarf-ID-Numbers) for the dwarfs' ID number assignments): 1-6, 8-9, 11, 13-29, 31-38, 40-42, 44-46, 48-56, 58, 64, 76, and 86. Set 0 with Carina III (file `set0wcariii.dat`) includes all of `set0.dat`'s dwarfs along with Carina III (ID number: 10). Set 0 with Ursa Major III (file `set0wumiii.dat`) includes all of `set0.dat`'s dwarfs along with Ursa Major III (ID number: 93).

To define a new target set, use the template `settemplate.dat`, which is a space-separated table of the following form:

    ############################################################
    # MADHAT (Model-Agnostic Dark Halo Analysis Tool) 
    # Dwarf Set: Template
    # Ref:
    #
    # ID: ID of dwarf galaxy to be analyzed
    # J: log10 of the J-factor [GeV^2 cm^-5] for the dwarf galaxy
    # +dJ: positive error in log10(J)
    # -dJ: negative error in log10(J)
    ###########################################################
    # ID          J       +dJ    -dJ
    46            19.41   .39     .40

## Dark Matter Model Files
A DMmodel.dat file contains a list of dark matter masses (in GeV), integrated (from from 1 to 100 GeV) photon spectra (as calculated with [PPPC4DMID](http://www.marcocirelli.net/PPPC4DMID.html)), and energy bin fractions (the fractions of the integrated energy spectrum contained in the 8bpd [8 bins per decade] energy bins). <!-- Copied some of this from the example DMmodel.dat’s header on the MADHATv2 GitHub --> There are six files of this type included in the MADHATv2 package. Four of such files are dmbb.dat, dmww.dat, dmmumu.dat, and dmtautau.dat, which are model files for dark matter annihilation to pairs of b quarks, W bosons, muons, and taus, respectively. The remaining two dark matter model files, dmboxa.dat and dmboxb.dat, are indicative of dark matter annihilation into a pair of scalars (each of mass 10 GeV and 60 GeV, respectively), with each scalar decaying into two photons, thereby producing box-like photon spectra. <!-- box spectra files descrips largely taken from 2024 paper -->
The dark matter model files are formatted according to the following example:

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
    10      0.8734      0.5029      0.2781      0.1349      ...
    20      2.7887      0.3787      0.2674      0.1713      ...
    50      7.7765      0.2575      0.2183      0.1752      ...
    100     13.6097     0.2009      0.1793      0.1567      ...
    200     21.0806     0.1520      0.1480      0.1396      ...
    500     33.6607     0.1153      0.1138      0.1109      ...
    ...     ...         ...         ...         ...         ... 

Please note that, for the sake of visual clarity, only the first 3 of the 16 8bpd energy bin fractions and only the first 6 of the 9 masses included in `dmbb.dat` are shown. Also, the integrated photon spectrum values and bin fraction values are rounded to the 4<sup>th</sup> decimal place relative to their values in the actual `dmbb.dat`. These DMmodel.dat files can have as many mass lines as one so chooses.