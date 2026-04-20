# Extraction-of-LFQ-in-TMT-Experiment
This code takes peptide-level TMT intensities and uses them to extract the contribution to the MS1 area under the curve.

The input is TMT intensities previously processed using the same parsimony approach as the RIANA output here. This code was written to process a correlation proteomics spatial experiment over a time course of cellular stress with three replicates per condition. The code sums the contribution of each fraction from the correlation proteomics experiment to get the overall samples intensity in the MS2 data before extracting sample contribution to the MS1 intensities. 
