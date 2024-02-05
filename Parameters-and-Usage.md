## Usage
### vcfdist &lt;query.vcf&gt; &lt;truth.vcf&gt; &lt;ref.fasta&gt; [optional arguments]

## Required Arguments
#### query.vcf
phased VCF file containing variant calls to evaluate 
#### truth.vcf
phased VCF file containing ground truth variant calls 
#### ref.fasta	
FASTA file containing draft reference sequence 

## Optional Arguments

### Inputs/Outputs:
#### -b, --bed &lt;STRING&gt;
BED file containing regions to evaluate
#### -v, --verbosity &lt;INTEGER&gt; [1]
printing verbosity (0: succinct, 1: default, 2:verbose)
#### -p, --prefix &lt;STRING&gt; [./]
prefix for output files (directory needs a trailing slash)
#### -n, --no-output-files
skip writing output files, only print summary to console

### Variant Filtering/Selection:
#### -f, --filter &lt;STRING1,STRING2...&gt; [ALL]
select just variants passing these FILTERs (OR operation)
#### -s, --smallest-variant &lt;INTEGER&gt; [1]
minimum variant size, smaller variants ignored (SNPs are size 1)
#### -l, --largest-variant &lt;INTEGER&gt; [5000]
maximum variant size, larger variants ignored
#### -sv, --sv-threshold &lt;INTEGER&gt; [50]
variants of this size or larger are considered SVs, not INDELs
#### -mn, --min-qual &lt;INTEGER&gt; [0]
minimum variant quality, lower qualities ignored
#### -mx, --max-qual &lt;INTEGER&gt; [60]
maximum variant quality, higher qualities kept but thresholded

### Clustering:
#### -c, --cluster (biwfa | size &lt;INTEGER&gt; | gap &lt;INTEGER&gt;) [size 50]
select clustering method (see documentation for details)
#### -i, --max-iterations &lt;INTEGER&gt; [4]
maximum iterations for expanding/merging clusters

### Re-Alignment:
#### -rq, --realign-query
realign query variants using Smith-Waterman parameters
#### -rt, --realign-truth
realign truth variants using Smith-Waterman parameters
#### -ro, --realign-only
standardize truth and query variant representations, then exit
#### -x, --mismatch-penalty &lt;INTEGER&gt; [3]
Smith-Waterman mismatch (substitution) penalty
#### -o, --gap-open-penalty &lt;INTEGER&gt; [2]
Smith-Waterman gap opening penalty
#### -e, --gap-extend-penalty &lt;INTEGER&gt; [1]
Smith-Waterman gap extension penalty

### Precision and Recall:
#### -ct, --credit-threshold &lt;FLOAT&gt; [0.70]
minimum partial credit to consider variant a true positive

### Phasing:
#### -pt, --phasing-threshold &lt;FLOAT&gt; [0.60]
minimum fractional reduction in edit distance over other phasing in order to consider this supercluster phased

### Distance:
#### -d, --distance
flag to include alignment distance calculations, skipped by default
#### -ex, --eval-mismatch-penalty &lt;INTEGER&gt; [3]
mismatch penalty (distance evaluation only)
#### -eo, --eval-gap-open-penalty &lt;INTEGER&gt; [2]
gap opening penalty (distance evaluation only)
#### -ee, --eval-gap-extend-penalty &lt;INTEGER&gt; [1]
gap extension penalty (distance evaluation only)

### Utilization:
#### -t, --max-threads &lt;INTEGER&gt; [64]
maximum threads to use for clustering and precision/recall alignment
#### -r, --max-ram &lt;FLOAT&gt; [64.000GB]
(approximate) maximum RAM to use for precision/recall alignment

### Miscellaneous:
#### -h, --help
prints a help message listing all required and optional command-line parameters
#### -a, --advanced
prints a help message listing all command-line parameters, including advanced options that are not recommended for most users
#### -ci, --citation
prints the BibTeX and MLA-formatted citations for vcfdist
#### -v, --version
prints the current version of vcfdist