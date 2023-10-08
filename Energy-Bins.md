MADHAT 2.0 includes the option to conduct an energy-binned analysis. These energy bins (in GeV) are:  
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
1. [74.98942093, 100]  

Please note that, in addition to setting `binning` to `1`, `NOBS_filepath` should be set to `PMFdata/NOBS_8_bins_per_decade.dat` and `pmf_data_filepath` should be set to `PMFdata/pmf_file_8_bins_per_decade.dat` within MADHAT_2_0.py if a binned analysis is desired.