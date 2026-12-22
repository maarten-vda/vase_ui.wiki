## Run the example

Use Python 3.10 or later and Git, or skip to [Docker](#docker) or [Apptainer](#apptainer). The commands below use a macOS or Linux shell. Cloning the repository gives you both the program and its example files.

```bash
git clone https://github.com/maarten-vda/vase_ui.git
cd vase_ui
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
vase_ui --input test_data/tooltip_annotations_vase.xlsx \
    --ped test_data/tooltip_annotations.ped --output results --offline
```

If you [download the ZIP](https://github.com/maarten-vda/vase_ui/archive/refs/heads/main.zip), extract it, open a terminal in the directory containing `setup.py` and start at `python3 -m venv .venv`. In a new terminal, run `source .venv/bin/activate` from that directory to use the same installation.

### Check the results

1. Open `results/tooltip_annotations_vase_report.html` in a browser. Find family `FAM001` and the sample column `TEST_PROBAND`.
2. Select **View per-gene report**. Both variants belong to `TP53`.
3. Open `results/tooltip_annotations_vase_per_gene.xlsx` and find `TP53` on `Sheet1`. With the default rules, `Candidate_genes` contains only headers. Check `rule_summary` to see how many genes passed each rule.

The example has one family and no parent samples, so it cannot show recurrence across families or establish a de novo call. The statistics file should list one singleton and two unique variants. See [[Reports and candidate genes]] for the full output list.

## Use your own files

If you skipped the example, you can install directly from GitHub in an active virtual environment. This installation omits the example directory.

```bash
python -m pip install git+https://github.com/maarten-vda/vase_ui.git
```

Pair each VASE Excel workbook with a tab-separated PED file. Use one worksheet per family. Match the worksheet name to the family ID and each sample column heading to the individual ID. Preserve leading zeroes by storing IDs as text in Excel.

The [example PED](https://github.com/maarten-vda/vase_ui/blob/main/test_data/tooltip_annotations.ped) has six fields in order — family ID, individual ID, father ID, mother ID, sex and affected status. Omit the header. Here both parents are unknown (`0`) and the individual is affected (`2`).

```tsv
FAM001	TEST_PROBAND	0	0	1	2
```

```bash
vase_ui --input cohort.xlsx --ped cohort.ped --output cohort_results --offline
```

`--offline` skips UniProt lookups for unmapped symbols. Add `--plots none` for reports alone or `--methods-report` to [record the run](https://github.com/maarten-vda/vase_ui/wiki/Recording-analysis-methods). Run `vase_ui --help` for the [full option list](https://github.com/maarten-vda/vase_ui#usageoptions).

### Compare workbooks

For multiple reports, list the workbook and PED paths in matching order. Each workbook uses its own pedigree.

    vase_ui --input file1.xlsx,file2.xlsx,file3.xlsx \
        --ped file1.ped,file2.ped,file3.ped --output results

`--output` names a directory that VASE UI creates if needed. Without `--output`, files are written to the current working directory. Each workbook needs a distinct filename stem because the stem forms the prefix for its outputs. Only the per-gene spreadsheets compare input files. For each peer workbook, `shared_gene_<filename>` is TRUE when the gene also appears there, and `n_isec_<filename>` counts identical sites in that gene. A shared gene can have zero identical sites.

## Docker

From the repository root, build and run the image with Docker. The image runs `vase_ui` as its entry point. Pass the arguments directly after the image name. These commands build a local image, mount the supplied inputs read-only and save the outputs to `results/` on the host.

    docker build -t vase_ui:local .
    mkdir -p results
    docker run --rm -v "$PWD/test_data:/input:ro" -v "$PWD/results:/output" vase_ui:local \
        --input /input/tooltip_annotations_vase.xlsx \
        --ped /input/tooltip_annotations.ped --output /output --offline

## Apptainer

Use Apptainer to pull the VASE UI image directly from Docker Hub. Docker is optional.

    apptainer pull vase_ui.sif docker://mvandenancker/vase_ui

Run the example from the repository root so that `test_data/` is available. With an Apptainer image named `vase_ui.sif`, invoke `vase_ui` explicitly after the image path.

    apptainer exec vase_ui.sif vase_ui --help
    mkdir -p results
    apptainer exec --bind "$PWD/test_data:/input:ro" --bind "$PWD/results:/output" \
        vase_ui.sif vase_ui --input /input/tooltip_annotations_vase.xlsx \
        --ped /input/tooltip_annotations.ped --output /output --offline

## Optional reference data for Python installations

Pulling the Apptainer image automatically downloads the following reference files as part of the image. For a Python installation, download only the files needed for the features you use. Basic reports and plots work without these downloads.

| Reference file | Used for | Command-line option |
| --- | --- | --- |
| [`goa_human.gaf.gz`](https://current.geneontology.org/annotations/goa_human.gaf.gz) | Human gene annotations for Gene Ontology (GO) scoring | `--goa GAF.GZ` |
| [`go.json`](https://purl.obolibrary.org/obo/go.json) | GO terms and their relationships for GO scoring | `--go JSON` |
| [`gencc.tsv`](https://thegencc.org/download/action/submissions-export-tsv?format=new) | GenCC gene–disease annotations | `--gencc FILE` |
| [`humap3_complex_pairs_20240929.pairsWprob`](https://humap3.proteincomplexes.org/static/downloads/humap3/humap3_complex_pairs_20240929.pairsWprob) | hu.MAP protein interactions for network scoring | `--humap FILE` |
| [`corum_human_5.3.tsv`](https://mips.helmholtz-muenchen.de/fastapi-corum/public/file/download_current_file?file_id=human&file_format=txt) | Human CORUM protein complexes for model optimisation | `--corum-complexes FILE` |

Pass `--goa`, `--go` and `--humap` directly to override individual reference paths in `--params`. Relative command-line paths start from the working directory. Omitted options keep their TOML settings or bundled defaults.

Generate both sets of scores using downloaded references and the bundled [training list](https://github.com/maarten-vda/vase_ui/blob/main/test_data/genes.tsv).

```bash
vase_ui --make_go_enrichments test_data/genes.tsv --make_humap_rwr test_data/genes.tsv \
    --goa data/goa_human.gaf.gz --go data/go.json \
    --humap data/humap3_complex_pairs_20240929.pairsWprob \
    --output results --offline
```

Alternatively, save these paths in `local.toml` and pass `--params local.toml`. Relative paths in the file resolve from its directory.

```toml
[references]
goa = "data/goa_human.gaf.gz"
go = "data/go.json"
humap = "data/humap3_complex_pairs_20240929.pairsWprob"
```

See [[Gene Ontology similarity]] and [[Gene scoring and optimisation]] for download instructions. Use `--corum-complexes data/corum_human_5.3.tsv` for optimisation and `--gencc data/gencc.tsv` for [[GenCC annotations]].
