# modulome_vpara

Code and data for the iModulon decomposition of the *Vibrio parahaemolyticus* RIMD 2210633
transcriptome compendium.

Independent component analysis of 280 publicly available RNA-seq profiles, drawn from 38
projects and covering 4,570 genes, returns 71 independently modulated gene sets (iModulons) that
reconstruct 61.6% of the variance in the compendium.

The decomposition is deposited as an iModulonDB-format dataset at
https://imodulondb.org/v_parahaemolyticus/vparahaemolyticus.

## Layout

```
data/           every input and output table of the pipeline, with the curation evidence
notebooks/      one notebook per pipeline stage, then one per figure
figures/        the six figures of the paper and its three supplementary figures
supplementary/  the four supplementary tables and the three data sets, as notebook 10 writes them
```

Nothing here needs to be downloaded. `data/` holds the expression matrix at each stage, the
decomposition, and the curated tables, so every notebook runs against files in this repository.
Where a step used another laboratory's deposit or a tool whose terms keep it out of this
repository, `data/` carries the result of that step and `NOTICE` names the source.

## The pipeline, in order

| stage | notebook | what it produces |
|---|---|---|
| 1 | `1_expression_QC.ipynb` | the expression matrix ICA receives, and the removal ledger behind it |
| 2 | `2_ica_dimensionality.ipynb` | the dimensionality scan and the 71 robust components |
| 3 | `3_thresholds_and_membership.ipynb` | gene membership, the 71 thresholds, explained variance |
| 4 | `4_trn_and_annotation.ipynb` | the curated TRN and the gene annotation |
| 5 | `5_regulon_enrichment.ipynb` | the 21 regulon-enriched iModulons and their two recalls |
| 6 | `6_motif_discovery.ipynb` | de novo motifs and their match to published matrices |
| 7 | `7_promoter_scan.ipynb` | the σ⁵⁴ and σ²⁸ promoter scores and their leave-one-out check |
| 8 | `8_genome_presence.ipynb` | presence of each system across complete RefSeq genomes |
| 9 | `9_figures.ipynb` | the six figures of the paper and the three supplementary figures |
| 10 | `10_supplementary_tables.ipynb` | the supplementary tables |

Stages 1 to 5 run in order. Stages 6, 7 and 8 each depend only on stages 1 to 4 and are
independent of each other. Stages 9 and 10 depend on everything above them.

## Key numbers

| | |
|---|---|
| runs retrieved from the SRA | 511 |
| samples reaching the count matrix | 463 |
| samples kept for ICA | 280, from 38 projects |
| genes | 4,570, after removing 258 shorter than 150 nt |
| dimensionality scanned | 10 to 240 in steps of 10 |
| dimensionality chosen | 230 |
| robust components | 71 |
| variance reconstructed | 61.6% |
| gene membership | D'Agostino *K*² cut-off 700, with six components at a cut-off of their own |
| curated TRN | 955 interactions over 62 regulators |
| conserved in another organism's decomposition | 40 of the 71 |

## Software

The decomposition uses PyModulon and the OptICA implementation of iModulonMiner. Motif work uses
the MEME Suite (MEME, Tomtom, FIMO) and genome presence uses BLAST+ TBLASTN. Each tool's version is
stated in the notebook that uses its output, and the paper's Materials and Methods gives every
parameter.

The MEME Suite and BLAST+ do not have to be installed. Their output is in `data/`, one file per
component under `data/motifs/` and one table per query for genome presence, and stages 6, 7 and 8
read and check those without invoking the tools again. PyModulon is imported by stages 3 and 5
and is not a pure-Python dependency chain; every other stage needs only pandas, numpy, scipy and
matplotlib.

## Citing

[TODO: citation once the paper has a DOI]

Third-party data and tools redistributed or relied on here are listed in `NOTICE`.
