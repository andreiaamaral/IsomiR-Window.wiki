![](https://github.com/andreiaamaral/IsomiR-Window/blob/master/IsomirPNGcopy_logo.jpg)

## Using the IsomiR Window standalone pipeline for the functional module

### Step 1 -Download functional.pl to perform miRNA target and gene set enrichment analysis on the set of identified targets 
This script performs the following automated analysis: a) target prediction of miRNAs or isomiRs by invoking Miranda and/or TargetScan in the case of animal genomes or by invoking Targetfinder in the case of plant genomes.

requires:

Species.pl
R_topGO.R
targetfinder.pl
targetscan_70.pl

   `perl functional.pl <jobID> $path_to_KB, $path_input_functional, $path_folder_inputs, $path_to_output, $species, $TargetScan, $miRanda, $targetFinder`
