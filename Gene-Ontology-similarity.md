## How the MANGO score works

MANGO ranks proteins by the Gene Ontology (GO) terms they share with a set of known causative genes. It scores molecular function, biological process and cellular component separately. A high rank suggests functional similarity to the training genes.

With the [default settings](https://github.com/maarten-vda/vase_ui/blob/main/data/params.toml), each term receives a weight

$$W_t = \frac{C_t}{f_t}$$

Here $C_t$ is the sum of training counts for proteins annotated with term $t$, and $f_t$ is the fraction of background proteins with that term. For the same training count, a rarer term contributes more weight.

For a protein $g$ with $N_g$ distinct terms in one aspect, the raw score is the average of their weights.

$$S(g) = \frac{1}{N_g}\sum_{t \in T_g} W_t$$

VASE UI ranks the raw scores against the background separately for each aspect, then averages the three normalised ranks. See [[Gene scoring and optimisation]] for alternative weighting settings and model validation.

## Using GO scores

If you already have a GO similarity TSV, supply it with `--make_go_enrichments`.

    vase_ui --input cohort.xlsx --ped cohort.ped \
        --output results --make_go_enrichments go_scores.tsv

To generate scores, prepare `gene_counts.tsv` with a gene symbol and the number of probands for whom that gene is causative on each line. Separate the fields with a tab and omit the header.

```
ATP1A1	45
DDX11	22
TTN	12
OBSCN	1
```

The Docker image includes the human GO annotations and ontology. For local Python runs, download these files into `data/` before generating scores.

    wget -P data https://current.geneontology.org/annotations/goa_human.gaf.gz
    wget -P data https://purl.obolibrary.org/obo/go.json

When you pass a gene list to `--make_go_enrichments`, VASE UI saves `go_enrichment_scores.tsv` in the output directory. All workbooks in the run share these scores. To reuse them in a later run, pass the saved TSV to the same option.

    vase_ui --input cohort.xlsx --ped cohort.ped \
        --output results --make_go_enrichments gene_counts.tsv

To generate only the scores, run the standalone script from the repository root. Its `--output` argument names the TSV file.

    python make_go_enrichments.py --input gene_counts.tsv --output go_scores.tsv

## GO scores and leave-one-gene-out validation

By default the workbook and HTML average the three normalised aspect scores, including recorded zeroes. For example, 0, 0.6 and 0.9 give 0.5. Previously the workbook returned 0 whenever any component was zero. Missing accessions or missing components leave the mean unavailable. HTML rounds to two decimal places. Generated aspect scores use the minimum rank in tied groups divided by the number of background accessions, so a raw zero can have a small positive percentile.

Both generation commands also write `<scores-stem>_terms.tsv` and `<scores-stem>_validation.tsv`. Keep these files alongside the corresponding scores when reusing them. The term table sums the selected training weights once per distinct term per accession. The GAF reader retains the first non-comment record and excludes negated (`NOT`) relationships. Regenerate scores to apply these corrections to earlier analyses.

Each validation fold removes a training gene's entire UniProt accession, including duplicate rows and aliases. VASE UI recomputes term weights, background scores and aspect percentiles using the remaining training genes. It ranks the held-out accession by mean GO score against the background after excluding remaining training accessions. The output records the candidate count, best and worst positions within a tie, midpoint rank as a percentage from the top, number of annotations and status. Genes without annotations and folds with no remaining training genes are reported separately and excluded from the curve.

With `--plots all`, the GO figures show the top ten training terms by summed training weight, the fifteen highest mean scores among locally mapped report genes, the best fifteen held-out ranks, and recovery across all evaluated folds. The curve compares recovery with random ranking and reports the top 1%, 5% and 10%. Ties receive fractional credit. The training list and term contributions cannot be reconstructed from a scores-only TSV, so in that case only the report-gene ranking is available.

This checks retrieval of previously associated genes within the supplied annotations. To test generalisation further, evaluate a separate set of subsequently published genes and compare recovery with random sets matched on annotation count. Keep the GO and annotation releases fixed across comparisons.
