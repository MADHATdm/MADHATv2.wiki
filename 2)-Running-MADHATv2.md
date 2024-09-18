Before running MADHATv2, one should ensure that the run parameters are set to their liking. Said parameters can be edited at the top of madhat2.py, shown below:

    #!/usr/bin/env python
    # coding: utf-8
    
    import numpy as np
    
    #dark matter model and target set filenames
    model_filename = "Input/dmbb.dat"
    set_filename = "Input/set0.dat"

    #target beta and related
    beta_target = 0.95
    beta_tolerance = 0.001

    #whether binning takes place, the type of weighting to take place, and related
    binning = 1
    weighting_type_flag = 1
    weights_original = np.array([[]])

    #parameters pertinent to the convergence aspect of the algorithm
    weight_raising_amount = 2
    convergence_tolerance = 1e-4

    #parameters related to different probability tolerances
    bgd_prob_sum_tolerance = 1e-4
    P_sig_ij_tol_denom = 1e4
    P_bar_zero_out_threshold_denom = 1e4
    energy_fraction_zero_out_threshold_denom = 1e4

These parameters can be described as follows:
* `model_filename`: <filepath/filename> for the particle physics model to be probed. For more details regarding this file, please see [Input Files and Formatting: Target Set Files](https://github.com/MADHATdm/MADHATv2/wiki/3\)-Input-Files-and-Formatting#target-set-files). <!-- "file path" over "filepath" in this context per https://english.stackexchange.com/questions/428215/filepath-or-file-path and how to make this comment per https://gist.github.com/jonikarppinen/47dc8c1d7ab7e911f4c9 -->
* `set_filename`: <filepath/filename> for the set of dwarfs to be used in the analysis. For more details regarding this file, please see [Input Files and Formatting: Dark Matter Model Files](https://github.com/MADHATdm/MADHATv2/wiki/3\)-Input-Files-and-Formatting#dark-matter-model-files). 
* `beta_target` (default = 0.95): sets the desired confidence level for the exclusion bound.
* `binning`: takes the value 0 or 1. If `binning` = 1, then a multi-energy-binned (8bpd) analysis will be performed. If `binning` = 0, then a single-energy-binned (1b) analysis will be performed. For more information, please see [Energy Bins](https://github.com/MADHATdm/MADHATv2/wiki/7\)-Energy-Bins).
* `weighting_type_flag`: takes the value 0 or 1. If `weighting_type_flag` = 1, then optimal weights will be calculated and used, as described in [Optimal Weights](https://github.com/MADHATdm/MADHATv2/wiki/6\)-Optimal-Weights). If `weighting_type_flag` = 0 then weights will be selected by the user, in the array `weights_original`. Please note that if `weighting_type_flag` is set to 0, `weights_original` must have a shape of (\<number of dwarfs being used in analysis\>, \<number of energy bins being used in analysis\>).
* `beta_tolerance` (default = 0.001): takes a positive value less than 1. Decreasing `beta_tolerance` improves accuracy, at the cost of computational efficiency.
* `weight_raising_amount` (default = 2): takes a positive value. Decreasing `weight_raising_amount` improves accuracy, at the cost of computational efficiency.
* `convergence_tolerance` (default = 0.0001): Decreasing `convergence_tolerance` improves accuracy, at the cost of computational efficiency
* `bgd_prob_sum_tolerance` (default = 0.0001): takes a positive value less than 1. Decreasing `bgd_prob_sum_tolerance` improves accuracy, at the cost of computational efficiency.
* `P_sig_ij_tol_denom` (default = 10^4): takes a positive value. Increasing `P_sig_ij_tol_denom` improves accuracy, at the cost of computational efficiency.
* `P_bar_zero_out_threshold_denom` (default = 10^4): takes a positive value. Increasing `P_bar_zero_out_threshold_denom` improves accuracy, at the cost of computational efficiency.
* `energy_fraction_zero_out_threshold_denom` (default = 10^4): takes a positive value. Increasing `energy_fraction_zero_out_threshold_denom` improves accuracy, at the cost of computational efficiency. 
<!-- * `NOBS_filename`: <filepath/filename> for the data to be used concerning photon counts from the target dwarfs. Please see [Energy Bins](https://github.com/MADHATdm/MADHATv2/wiki/7\)-Energy-Bins) for more information. -->
<!-- * `pmf_data_filename`: <filepath/filename> for the background count probability mass functions to be used. Please see [Energy Bins](https://github.com/MADHATdm/MADHATv2/wiki/7\)-Energy-Bins) for more information. --><!-- I reminded myself how to do comments via the Optimal Weighting page of the Wiki I think after Googling and looking at this article: https://gist.github.com/jonikarppinen/47dc8c1d7ab7e911f4c9 -->

In order to run MADHATv2, type

    python3 madhat2.py

in the command line (while in the directory in which madhat2.py is located, namely MADHAT_2_0), and press Enter/Return.