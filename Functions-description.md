LASCA pipeline library include different functions and utilities.  

| Function  | Description|
| ------------- | ------------- |
| weibul_func(x,arg1,arg2,arg3)  | Fitting Weibull distribution in data.  |
| convert_to_log10_square_matrix(q_vals_array)  | Convert q-values array from **Get_pvalue_v7** function to log10(q-value) square matrix, where **q_vals_array** - is an array with q-values for each interaction. |
| Get_pvalue_v7 | Function perform fitting of Weibull distribution in data, calculate p-values, adjust p-values by FDR correction and return an array with q-values.<br>_Arguments:_<br>**raw_mtx** - Not balanced HiC matrix used to calculate coverage.<br>**mtx** - Corrected HiC matrix (balanced).<br>**resolution** - HiC resolution in bp.<br>**first_anchor_coordinate last_anchor_coordinate**- Coordinates in bp of region to analyze (to analyze full chromosome set to first_anchor_coordinate=0 and last_anchor_coordinate=length of chromosome).<br>**distance_bp** - Upper threshold distance in bp to search interactions (should be set to biological relevant value).<br>**FDR** - FDR correction (default 0.05).<br>**bin_coverage** - Mean coverage of diagonal of matrix to take into analysis (default: 0.25).<br>**q** - Set up quantile value (default: 0.95). Setting up model strength.<br> |
| Get_qvals_mtx_v2 | Makes q-values array, used for clusterization |
| cluster_dots | Function perform clustering of significant dots and return table with x,y coordinates, intensity (# of HiC contacts) and cluster label.<br>_Arguments:_<br>**qvals_mtx** - Matrix of q_values produced by Get_qvals_mtx_v2 function.<br>**mtx** - Corrected HiC matrix.<br>
**min_cluster_size** - Minimun size of podsible loop in dots.<br>

**p_value_treshold** - Minimum q value to assign dot as significant.<br>
**filter_by_coverage** - If true then algorithm filter out dots near low coverage bins by user distance in bins.<br>
**min_coverage** - Works when **filter_by_coverage** == True, minimum sum in bin to select as coverage (calculated on normalized matrix).<br>
**filter_dist** - works when **filter_by_coverage** == True, +/- distance around low coverage bin.<br>