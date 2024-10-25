MADHATv2 includes the option to adjust the energy binning of your analysis. 

## Single-Bin Energy Binning

It is possible to conduct one's analysis using a trivial, single-bin energy binning. We've denoted the single-energy-binned approach as "1b" (short for "1 bin"). The flag `binning` should be set to `0` in line 15 in this case.

## 16-Bin Energy Binning

One can also conduct an analysis using a pre-made set of 16 evenly-spaced logarithmic <!-- Thanks spell check! -->bins. We've denoted this choice of binning as "8bpd" (short for "8 bins per decade"). These energy bins (in GeV) are:  
1. [1, 1.33352143)  
1. [1.33352143, 1.77827941)  
1. [1.77827941, 2.37137371)  
1. [2.37137371, 3.16227766)  
1. [3.16227766, 4.21696503)  
1. [4.21696503, 5.62341325)  
1. [5.62341325, 7.49894209)  
1. [7.49894209, 10)  
1. [10, 13.33521432)  
1. [13.33521432, 17.7827941)  
1. [17.7827941, 23.71373706)  
1. [23.71373706, 31.6227766)  
1. [31.6227766, 42.16965034)  
1. [42.16965034, 56.23413252)  
1. [56.23413252, 74.98942093)  
1. [74.98942093, 100].  

The `binning` flag should be set to `1` in line 15 to use this binning scheme.

## Custom Energy Binning

If one wishes to create and implement their own energy binning scheme, they would need to create an observed count file and a pmf file both with the desired energy binning. The code of `madhat2.py` would also have to be tweaked to allow for this analysis. A relatively simple, acceptable tweak would be to set the values of `NOBS_filename` and `pmf_data_filename` in lines 33 and 34, respectively, to the filepaths of the custom observed count file and custom pmf file, respectively. With this code modification, one would enact the custom-energy-bin analysis by running `madhat2.py` with the `binning` flag set to `1` in line 15.

<!-- Used this somewhat to educate saying "filepath" above vs "filename" and "`filepath/filename`" -->
<!-- Please note that, in addition to setting `binning` to `1`, `NOBS_filepath` should be set to `PMFdata/nobs8bpd.dat` and `pmf_data_filepath` should be set to `PMFdata/pmf8bpd.dat` within `madhat2.py` if a multi-energy-binned analysis is desired.  -->
<!-- -->
<!--  Please note that, in addition to setting `binning` to `0`, `NOBS_filepath` should be set to `PMFdata/nobs1b.dat` and `pmf_data_filepath` should be set to `PMFdata/pmf1b.dat` within `madhat2.py` if a single-energy-binned analysis is desired. --><!-- I relearned how to write comments in Markdown (right?) via looking at the Markdown (right?) of "Running MADHATv2" I think. -->