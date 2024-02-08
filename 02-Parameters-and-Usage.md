# Usage
vcfdist &lt;query.vcf&gt; &lt;truth.vcf&gt; &lt;ref.fasta&gt; [optional arguments]

# Required Arguments
### query.vcf
*type: string, default: none*

phased VCF file containing variant calls to evaluate 

### truth.vcf
*type: string, default: none*

phased VCF file containing ground truth variant calls 

### ref.fasta	
*type: string, default: none*

FASTA file containing draft reference sequence 

# Optional Arguments

## Inputs/Outputs:
### -b, --bed
*type: string, default: none*

BED file containing regions to evaluate

### -v, --verbosity
*type: integer, default: 1*

printing verbosity (0: succinct, 1: default, 2:verbose)

### -p, --prefix
*type: string, default: ./*

prefix for output files (directory needs a trailing slash)

### -n, --no-output-files
*type: flag*

skip writing output files, only print summary to console

## Variant Filtering/Selection:
### -f, --filter
*type: comma-separated string, default: all variants pass filtering stage*

select just variants passing these FILTERs (OR operation)

### -s, --smallest-variant
*type: integer, default: 1*

minimum variant size, smaller variants ignored (SNPs are size 1)

### -l, --largest-variant
*type: integer, default: 5000*

maximum variant size, larger variants ignored

### -sv, --sv-threshold
*type: integer, default: 50*

variants of this size or larger are considered SVs, not INDELs

### -mn, --min-qual
*type: integer, default: 0*

minimum variant quality, lower qualities ignored

### -mx, --max-qual
*type: integer, default: 60*

maximum variant quality, higher qualities kept but thresholded

## Clustering:
### -c, --cluster
*type: string [and integer], default: biwfa*

select clustering method, one of: `biwfa`, `size N`, and `gap N`
#### biwfa
Clusters are generated using bi-directional wave-front alignment, essentially an efficient algorithm for finding possible alternate alignments (and therefore if nearby variants are independent). See the papers on [BiWFA](https://academic.oup.com/bioinformatics/article/39/2/btad074/7030690) and [WFA](https://academic.oup.com/bioinformatics/article/37/4/456/5904262) for more details. This is the currently recommended (and default) vcfdist clustering algorithm because it is the most accurate; it will always find dependencies if they exist. However, when evaluating large structural variants (above 1kbp) it tends to create large clusters, which results in large memory usage and slower evaluations. For evaluating large variants, `--cluster size 100` may be preferable.

#### gap N
Gap-based clustering is the simplest and fastest clustering method: group together all variants less than N bases apart. It is also the least accurate, and will miss variant dependencies if N is too small. Conversely, as N nears the reciprocal of the background rate of genomic variation between humans (one SNP every 1000 bases), clusters will grow to be very large. We recommend 50 < N < 200, and to limit evaluations to small variants when using this option.

#### size N
This is a heuristic that compromises in terms of efficiency and accuracy, basically extending the gap N heuristic to work with larger variants. Once a variant is larger than size N, the required gap to consider it independent of an adjacent variant is the size of the variant, instead of N. 

### -i, --max-iterations
*type: integer, default: 4*

maximum iterations for expanding/merging clusters

## Re-Alignment:
### -rq, --realign-query
*type: flag*

realign query variants using Smith-Waterman parameters

### -rt, --realign-truth
*type: flag*

realign truth variants using Smith-Waterman parameters

### -ro, --realign-only
*type: flag*

standardize truth and query variant representations, then exit

### -x, --mismatch-penalty
*type: integer, default: 3*

Smith-Waterman mismatch (substitution) penalty

### -o, --gap-open-penalty
*type: integer, default: 2*

Smith-Waterman gap opening penalty

### -e, --gap-extend-penalty
*type: integer, default: 1*

Smith-Waterman gap extension penalty

## Precision and Recall:
### -ct, --credit-threshold 
*type: float, default: 0.70*

minimum partial credit to consider variant a true positive

## Phasing:
### -pt, --phasing-threshold 
*type: float, default: 0.60*

minimum fractional reduction in edit distance over other phasing in order to consider this supercluster phased

## Distance:
### -d, --distance
*type: flag*

flag to include alignment distance calculations, skipped by default

### -ex, --eval-mismatch-penalty
*type: integer, default: 3*

mismatch penalty (distance evaluation only)

### -eo, --eval-gap-open-penalty
*type: integer, default: 2*

gap opening penalty (distance evaluation only)

### -ee, --eval-gap-extend-penalty
*type: integer, default: 1*

gap extension penalty (distance evaluation only)

## Utilization:
### -t, --max-threads
*type: integer, default: 64*

maximum threads to use for clustering and precision/recall alignment

### -r, --max-ram
*type: float, default: 64.000*

(approximate) maximum RAM to use for precision/recall alignment

## Miscellaneous:
### -h, --help
*type: flag*

prints a help message listing all required and optional command-line parameters

### -a, --advanced
*type: flag*

prints a help message listing all command-line parameters, including advanced options that are not recommended for most users

### -ci, --citation
*type: flag*
prints the BibTeX and MLA-formatted citations for vcfdist

### -v, --version
prints the current version of vcfdist