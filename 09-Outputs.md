# Output `.txt` Files
### parameters.txt
This file stores all internal and command-line parameters used by vcfdist (for reproducibility and debugging purposes). Each line stores a single parameter in the format `parameter = value`.

# Output `.tsv` Files
`.tsv`, or tab-separated value files, are a simple text-based format used to store vcfdist's output.

## Variants
### query.tsv, truth.tsv
Reports detailed information regarding each variant.
| Column | Type | Description |
| ------ | ---- | ----------- |
| CONTIG | string | Name of the contig on which this variant is located. |
| POS | integer | 0-based index of genomic position where this variant occurs on this contig. Insertions occur before this base. |
| HAP | integer | Variant occurs on this haplotype (0 or 1 if diploid). |
| REF | string | Reference allele of this variant. |
| ALT | string | Alternate allele of this variant. |
| QUAL | float | Quality score of this variant. |
| TYPE | categorical | Type of variant (REF/SNP/INS/DEL/CPX). |
| ERR_TYPE | categorical | Classification error type (TP/FP/FN). |
| CREDIT | float | Fraction of partial credit (in terms of correctness) that this variant received. --credit-threshold determines whether it is a true or false positive. |
| CLUSTER | integer | 0-based index of the cluster on the current haplotype of this contig containing this variant. |
| SUPERCLUSTER | integer | 0-based index of the supercluster on this contig containing this variant. |
| SYNC_GROUP | integer | 0-based index of credit grouping for variants on this haplotype and within this supercluster. |
| LOCATION | categorical | Location of variant relative to BED regions (INSIDE/OUTSIDE/BORDER/OFF_CTG) |

## Clusters
### superclusters.tsv
Reports the size, location, and composition of each supercluster.
| Column | Type | Description |
| ------ | ---- | ----------- |
| CONTIG | string | Name of the contig on which this supercluster is located. |
| SUPERCLUSTER | integer | 0-based index of supercluster on this contig. |
| START | integer | 0-based leftmost genomic position of this supercluster on this contig, inclusive. |
| STOP | integer | 0-based rightmost genomic position of this supercluster on this contig, exclusive |
| SIZE | integer | |
| QUERY1_VARS | integer | |
| QUERY2_VARS | integer | |
| TRUTH1_VARS | integer | |
| TRUTH2_VARS | integer | |
| ORIG_ED | integer | |
| SWAP_ED | integer | |
| PHASE_STATE | integer | |
| SC_PHASE | categorical | |
| PHASE_SET | integer | |
| PHASE_BLOCK | integer | |
| FLIP_ERROR | integer | |

| CONTIG | SUPERCLUSTER | START | STOP | SIZE | QUERY1_VARS | QUERY2_VARS | TRUTH1_VARS | TRUTH2_VARS | ORIG_ED | SWAP_ED | PHASE | PHASE_BLOCK |
|-|-|-|-|-|-|-|-|-|-|-|-|

## Precision and Recall
### precision-recall-summary.tsv
High-level precision/recall overview of SNP/INDEL performance. For each category (SNP/INDEL), there is one line for performance at the chosen minimum quality score, and one line for the quality score threshold that results in the best performance.

| VAR_TYPE | MIN_QUAL | TRUTH_TP | QUERY_TP | TRUTH_FN | QUERY_FP | PREC | RECALL | F1_SCORE | F1_QSCORE |
|-|-|-|-|-|-|-|-|-|-|

### precision-recall.tsv
For each category (SNP/INDEL), there is one line reporting the precison/recall performance at each possible quality score.

| VAR_TYPE | MIN_QUAL | PREC | RECALL | F1_SCORE | TRUTH_TOTAL | TRUTH_TP | TRUTH_PP | TRUTH_FN | QUERY_TOTAL | QUERY_TP | QUERY_PP | QUERY_FP |
|-|-|-|-|-|-|-|-|-|-|-|-|-|

## Phasing Analysis
### phase-blocks.tsv
Reports the size, location, and composition of each phase block.
| Column | Type | Description |
| ------ | ---- | ----------- |
| CONTIG | string | Name of the contig which contains the current phase block. |
| PHASE_BLOCK | integer | 0-based index of this phase block within the contig. |
| START | integer | 0-based index of the leftmost genomic position within current phase block, inclusive. |
| STOP | integer | 0-based index of the rightmost genomic position within current phase block, exclusive. |
| SIZE | integer | Size of the current phase block. |
| SUPERCLUSTERS | integer | Total superclusters comprising this phase block. |
| FLIP_ERRORS | integer | Total flip errors that occur within this phase block. |
| SWITCH_ERRORS | integer | Total switch errors that occur within this phase block. |

### phasing-summary.tsv
High-level summary of phasing performance.
| Column | Type | Description |
| ------ | ---- | ----------- |
| PHASE_BLOCKS | integer | Total phase blocks, across all evaluated contigs. |
| SWITCH_ERRORS | integer | Total switch errors, across all evaluated contigs. |
| FLIP_ERRORS | integer | Total flip errors, across all evaluated contigs. |
| NG_50 | integer | NG50 (break regions on new phase block), across all evaluated contigs. |
| SWITCH_NGC50 | integer | Switch NGC50 (break regions on new phase block or switch error), across all evaluated contigs. |
| SWITCHFLIP_NGC50 | integer | Switchflip NGC50 (break regions on new phase block, switch error, or flip error), across all evaluated contigs. |

### switchflips.tsv
Detailed breakdown of all switch and flip errors. 
| Column | Type | Description |
| ------ | ---- | ----------- |
| CONTIG | string | Contig on which phasing error occurred. |
| START | integer | 0-based index of leftmost genomic position where phasing error could have occurred. |
| STOP | integer | 0-based index of rightmost genomic position where phasing error could have occurred. |
| SWITCH_TYPE | categorical | Type of phasing error. |
| SUPERCLUSTER | integer | 0-based index of supercluster on this contig where the phasing error occurred. |
| PHASE_BLOCK | integer | 0-based index of phase block on this contig which the phasing error occurred within. |

## Alignment Distance
### distance-summary.tsv
High-level alignment distance overview of SNP/INDEL performance. For each category (SNP/INDEL/ALL), there is one line for performance at the minimum, best, and maximum quality score threshold.

| VAR_TYPE | MIN_QUAL | EDIT_DIST | DISTINCT_EDITS | ED_QSCORE | DE_QSCORE | ALN_QSCORE |
|-|-|-|-|-|-|-|

### distance.tsv
There is one line reporting the alignment distance performance at each possible quality score.

| MIN_QUAL | SUB_DE | INS_DE | DEL_DE | SUB_ED | INS_ED | DEL_ED | DISTINCT_EDITS | EDIT_DIST | ALN_SCORE | ALN_QSCORE |
|-|-|-|-|-|-|-|-|-|-|-|

### edits.tsv
This file reports for each edit (where called query sequence differs from truth sequence) the contig, pos, hap, len, supercluster, and the quality range for which these edits occur.

| CONTIG | START | HAP | TYPE | SIZE | SUPERCLUSTER | MIN_QUAL | MAX_QUAL
|-|-|-|-|-|-|-|-|

# Output `.vcf` Files
### orig-query.vcf, orig-truth.vcf
Original query and truth VCFs, as parsed by vcfdist.

### query.vcf, truth.vcf
Output query and truth VCFs, standardized by vcfdist (at point C).

### Field Descriptions
| NAME | TYPE | DESCRIPTION |
|------|------|--------------------------------------------------------------|
| TYPE | string | Specific variant type (REF/SNP/INS/DEL/CPX). |
| VAR_TYPE | string | General variant type (ALL/SNP/INDEL). |
| ERR_TYPE | string | Classification error type (TP/FP/FN,PP). |
| MIN_QUAL | integer | Variants with at least this quality are retained. |
| (QUERY/TRUTH)_TOTAL | integer | Total count of query/truth variants. |
| (QUERY/TRUTH)_TP | integer | Total count of query/truth true positive variants. |
| (QUERY/TRUTH)_PP | integer | Total count of query/truth partial positive variants. |
| TRUTH_FN | integer | Total count of truth false negative variants. |
| QUERY_FP | integer | Total count of query false positive variants. |
| PREC | float | Variant calling precision [0,1]. |
| RECALL | float | Variant calling recall [0,1]. |
| F1_SCORE | float | Variant calling F1-score [0,1]. |
| (F1/ED/DE/ALN)_QSCORE | float | Quality score representation of various metrics [0,100] |
| EDIT_DIST | integer | Edit distance between query and truth after applying eligible variants (Calculated at design point B). |
| (SUB/INS/DEL)_ED | integer | Total edit distance for edits of a particular type. |
| DISTINCT_EDITS | integer | Distinct edits between query and truth after applying eligible variants (Calculated at design point B). |
| (SUB/INS/DEL)_DE | integer | Total distinct edits for edits of a particular type. |
| ALN_SCORE | integer | Total alignment score of query to truth after applying eligible variants (Calculated at design point B). |
| CONTIG | string | Contig which region is located on. |
| START | integer | 0-based index of leftmost position of current region. |
| STOP | integer | 0-based index of rightmost position of current region. |
| HAP | integer | Haplotype of current region (0/1). |
| SIZE | integer | Size of current region. |
| QUAL | float | Quality of current variant. |
| (SUPER)CLUSTER(S) | integer | Either 0-based index of or total (super)clusters in this region (per contig). |
| (QUERY/TRUTH)(1/2)_VARS | integer | Total variants on a particular haplotype within this region. |
| (ORIG/SWAP)_ED | integer | Total edit distance (minimum) of supercluster for both possible phasings. |
| PHASE | char | Character representing phasing. (=/X/?) for same, swap, unknown |
| PHASE_BLOCK | integer | 0-based index of current phase block within contig. |
| BLOCK_STATE | integer | Current phase state for truth to query haplotype mapping (0 = T1Q1:T2Q2, 1 = T1Q2:Q2T1). |
| POS | integer | 0-based index of position within contig. |
| REF/ALT | string | String of reference/alternate sequence at this position. |
| CREDIT | float | Fraction of partial credit this variant received. |
| SYNC_GROUP | integer | 0-based index of credit grouping for variants for this supercluster and haplotype. |
| LOCATION | string | Location of variant relative to BED regions (INSIDE/OUTSIDE/BORDER/OFF CTG)|