* STEP 1: go to [piLINCS](http://eh3.uc.edu/pilincs/#/)
* STEP 2: go to [Export tab](http://eh3.uc.edu/pilincs/#/export/0)
* STEP 3: use 'Filters' in conjunction with a recommender system to restrict your set of profiles to a subset of tuples (assay, cell type, perturbation)

For STEP 3, just start typing the name of your favorite cell type (e.g., M to see MCF7 listed below) or perturbation (e.g. R to see Resveratrol listed below).

* STEP 4: use radio buttons of the 'Filters' to define the type of profiles to be exported, selecting from 
     * Raw data: original profiles from Panorama, each replicate/data point as individual entry
     * Profiles: original data from Panorama, but organized as actual profiles
     * Merged profiles: replicated collapsed to average profiles (with min and max values) given

* STEP 5: use the Export button or use the corresponding API link included below, with "Specified export is also available with API call" prompt.

Note that the data exported in STEP4 will be a subset constructed in conjunction with tuple filters defined in STEP 3. For example, for (P100+GCP,MCF7,Resveratrol) tuple the following API call (and the corresponding data set) will be constracted.

Note also, that the format used to export data through this mechanism is JSON, with a structure that reflects the type of profile (raw vs. profile vs. merged profile) and should be easy to decipher (search for entries within JSON nested lists delineated by {}).