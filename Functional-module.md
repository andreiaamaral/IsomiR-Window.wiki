![](https://github.com/andreiaamaral/IsomiR-Window/blob/master/IsomirPNGcopy_logo.jpg)

## Using the IsomiR Window standalone pipeline for the functional module

### Step 1 -Download functional.pl to perform miRNA target and gene set enrichment analysis on the set of identified targets 
This script performs the following automated analysis: a) target prediction of miRNAs or isomiRs by invoking Miranda and/or TargetScan in the case of animal genomes or by invoking Targetfinder in the case of plant genomes.

In case you have not created as instructed in the Annotation module wiki page, create directory:

**/Knowledge_bases** --> directory with genome assemblies (fasta and indexed genomes), RNAcentral.gff3 and miRBase.gff and 3'UTR (to receive these knowledge bases please send email to **isomiR_window1.0@gmail.com** write the species code in subject. Then you will receive a link to transfer all the required files.

Species code 

Requires:

**Species.pl**
**R_topGO.R**
**targetfinder.pl**
**targetscan_70.pl**

   `perl functional.pl <jobID> , $path_input_functional, $path_folder_inputs, $path_to_output, $species, $TargetScan, $miRanda, $targetFinder`
