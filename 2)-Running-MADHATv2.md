To verify proper installation, one can run the unedited `madhat21.py` in the MADHATv2 directory using the command
- `python3 madhat21.py -m dmtest.dat -s set1.dat`,

which should produce the following output and a corresponding `output.log` file in the main directory. Note: this can take over 10 minutes to complete.

    # #####################################################################################################################################################################
    # # Fermi_Pass8R3_239557417_681169985
    # ###################################################################################OUTPUT############################################################################
    # # Mass(GeV)   Spectrum     Beta    Nbound    PhiPP(cm^3 s^-1 GeV^-2)   +dPhiPP            -dPhiPP            sigv(cm^3 s^-1)      +dsigv             -dsigv
    10	0.873413671312204	0.95	0	2.07728810088416e-30	3.85796911503081e-30	1.42164670433375e-30	5.97745902220434e-27	1.11014222265131e-26	4.09083117338893e-27
    100	13.6097161539018	0.95	0	2.39475857637635e-30	4.42657016289428e-30	1.62577108022339e-30	4.42234407571135e-26	8.17444252155784e-26	3.00227303746331e-26
    1000	45.7897194431443	0.95	0	1.10937190337392e-30	2.0220063520576e-30	7.59969130134701e-31	6.08904298016656e-25	1.10982471670717e-24	4.17126545472846e-25


In following runs, one should make sure the following parameters are set to their liking. Said parameters can be edited at the top of `madhat21.py`, shown below:

    #!/usr/bin/env python
    # coding: utf-8
    
    imports…
    
    #default model and set files
    default_models = ['dmbb.dat'] 
    default_sets = ['set1.dat']
    formatted_output = False 

    #target beta and tolerance, maximum iterations
    beta_target = 0.95
    beta_tolerance = 0.001
    beta_background = 0.90 
    MAX_CONVERGENCE_ITERATIONS = 200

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
* `default_models`: an array of <filepath/filename> for the particle physics models to be probed. For more details regarding this file, please see [Input Files and Formatting: Target Set Files](https://github.com/MADHATdm/MADHATv2/wiki/3\)-Input-Files-and-Formatting#target-set-files). <!-- "file path" over "filepath" in this context per https://english.stackexchange.com/questions/428215/filepath-or-file-path and how to make this comment per https://gist.github.com/jonikarppinen/47dc8c1d7ab7e911f4c9 -->
* `default_sets`: an array of <filepath/filename> for the sets of dwarfs to be used in the analysis. For more details regarding this file, please see [Input Files and Formatting: Dark Matter Model Files](https://github.com/MADHATdm/MADHATv2/wiki/3\)-Input-Files-and-Formatting#dark-matter-model-files). 
* `formatted_output` (default False): sets whether the output is in a more human-readable space-separated format or the default tab-separated (as used in version 2.0)
* `beta_target` (default = 0.95): sets the desired confidence level for the exclusion bound.
* `beta_background` (default = 0.90): sets the threshold for background model validation. If beta > this value when Phi_PP = 1e-60, it suggests observed counts are much lower than background predictions, indicating potential issues with the background model.
* `binning`: takes the value 0 or 1. If `binning` = 1, then a multi-energy-binned (8bpd) analysis will be performed. If `binning` = 0, then a single-energy-binned (1b) analysis will be performed. For more information, please see [Energy Bins](https://github.com/MADHATdm/MADHATv2/wiki/7\)-Energy-Bins).
* `weighting_type_flag`: takes the value 0 or 1. If `weighting_type_flag` = 1, then optimal weights will be calculated and used, as described in [Target Weights](https://github.com/MADHATdm/MADHATv2/wiki/6\)-Target-Weights). If `weighting_type_flag` = 0 then weights will be selected by the user, in the array `weights_original`. Please note that if `weighting_type_flag` is set to 0, `weights_original` must have a shape of (\<number of dwarfs being used in analysis\>, \<number of energy bins being used in analysis\>).
* `beta_tolerance` (default = 0.001): takes a positive value less than 1. Decreasing `beta_tolerance` improves accuracy, at the cost of computational efficiency.
* `weight_raising_amount` (default = 2): takes a positive value. Decreasing `weight_raising_amount` improves accuracy, at the cost of computational efficiency.
* `convergence_tolerance` (default = 0.0001): Decreasing `convergence_tolerance` improves accuracy, at the cost of computational efficiency
* `bgd_prob_sum_tolerance` (default = 0.0001): takes a positive value less than 1. Decreasing `bgd_prob_sum_tolerance` improves accuracy, at the cost of computational efficiency.
* `P_sig_ij_tol_denom` (default = 10^4): takes a positive value. Increasing `P_sig_ij_tol_denom` improves accuracy, at the cost of computational efficiency.
* `P_bar_zero_out_threshold_denom` (default = 10^4): takes a positive value. Increasing `P_bar_zero_out_threshold_denom` improves accuracy, at the cost of computational efficiency.
* `energy_fraction_zero_out_threshold_denom` (default = 10^4): takes a positive value. Increasing `energy_fraction_zero_out_threshold_denom` improves accuracy, at the cost of computational efficiency. 
<!-- * `NOBS_filename`: <filepath/filename> for the data to be used concerning photon counts from the target dwarfs. Please see [Energy Bins](https://github.com/MADHATdm/MADHATv2/wiki/7\)-Energy-Bins) for more information. -->
<!-- * `pmf_data_filename`: <filepath/filename> for the background count probability mass functions to be used. Please see [Energy Bins](https://github.com/MADHATdm/MADHATv2/wiki/7\)-Energy-Bins) for more information. --><!-- I reminded myself how to do comments via the Optimal Weighting page of the Wiki I think after Googling and looking at this article: https://gist.github.com/jonikarppinen/47dc8c1d7ab7e911f4c9 -->