# Configuration options

Default values for pipeline parameters can be found in configuration files in the `C-SAR` module sub-directories:

* [BAGEL2](https://gitlab.internal.sanger.ac.uk/casm/team113/nextflow_pipeines/nf-single-crispr/-/tree/develop/modules/BAGEL2/config/common)
* [CRISPRcleanR](https://gitlab.internal.sanger.ac.uk/casm/team113/nextflow_pipeines/nf-single-crispr/-/tree/develop/modules/CRISPRcleanR/config/common)
* [MAGeCK](https://gitlab.internal.sanger.ac.uk/casm/team113/nextflow_pipeines/nf-single-crispr/-/blob/develop/modules/MAGeCK/config/common)
* [QC](https://gitlab.internal.sanger.ac.uk/casm/team113/nextflow_pipeines/nf-single-crispr/-/blob/develop/modules/crispr_qc/config/common)
* [Utilities](https://gitlab.internal.sanger.ac.uk/casm/team113/nextflow_pipeines/nf-single-crispr/-/blob/develop/modules/crispr_utils/config/common)


The values for these parameters may be changed by specifying the parameters directly on the command line, or by submitting a configuration file, as described in the tutorial.

## Basic usage

The following are basic parameters for the pipeline:

| Parameter | Description |
| ---- | ----|      
| --counts | Path to the directory with read count files (required) |
| --library | Path to the guide library file (required) |
| --info | Path to the sample mapping file (required) |
| --name | Name for the pipeline run (optional) |
| --outdir | The output directory where the results will be saved (optional) |
| --help | Show the basic pipeline usage |

## Stage toggling

To exclude certain pipeline steps, use one or more of these flags:

| Parameter | Description |
| ---- | ----|
| --no_qc | Do not run quality control |
| --no_duplicate_removal | Do not run duplicate guide removal |
| --no_filter | Do not run guide filtering by read count |
| --no_normalisation | Do not run normalisation |
| --no_correction | Do not run correction |
| --no_crisprcleanr | Do not run CRISPRcleanR correction |
| --no_mageck | Do not run MAGeCK |
| --no_bagel | Do not run BAGEL |
| --no_analysis | Don't run analysis (i.e. only run sample merging and initial read count QC) |

## Input data parameters

The following parameters are used to specify the input file formats.

The input file formats for the required input files is fairly flexible, as the file can contain the required columns in any order, with any column delimiter, with or without a column header, as long as the non-default column delimiters and indices are specified using the parameters below. Note that the same parameters are listed again below the various pipeline steps where they are used (e.g.: quality control, CRISPRcleanR).

### Counts

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --counts_header | Header line is present in read count files | true |
| --counts_delim | Column delimiter in the read count files | '\t' |
| --count_id_column_index | 1-based index of the sgRNA ID column in the read count files | 1 |
| --count_gene_column_index | 1-based index of the gene name column in the read count files | 2 |
| --count_count_column_index | 1-based index of read count column in the read count files | 3 |

### Sample metadata (info)

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --info_filename_column_index | 1-based index of the filename column in the sample mapping file | 1 |
| --info_label_column_index | 1-based index of the sample label column in the sample mapping file (used in plots) | 2 |
| --info_plasmid_column_index | 1-based index of the plasmid column in the sample mapping file | 3 |
| --info_control_column_index | 1-based index of the control column in the sample mapping file | 4 |
| --info_treatment_column_index | 1-based index of the treatment column in the sample mapping file | 5 |
| --info_group_column_index | 1-based index of the group column in the sample mapping file (optional) | - |
| --info_reads_column_index | 1-based index of the reads column in the sample mapping file (optional) | - |
| --info_delim | column delimiter in the sample mapping file | "\t" |
| --info_header | header line is present in metadata files | true |

### sgRNA library

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --library_header | Header line is present in the library file | true |
| --library_delim | Column delimiter in the library file | '\t' |
| --library_id_column_index | 1-based index of the sgRNA ID column in the library file | 1 |
| --library_gene_column_index | 1-based index of the gene name column in the library file | 2 |

#### Required only if running CRISPRcleanR

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --library_chr_column_index | 1-based index of the chromosome column in the library file | 3 |
| --library_start_column_index | 1-based index of the genomic start position column in the library file | 4 |
| --library_end_column_index | 1-based index of the genomic end position column in the library file | 5 |

## Removing user-defined guides

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --remove_guides | Path to file with sgRNA identifiers to remove | null |

## Filtering low count guides

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --filter_type | Remove low count guides based on read counts in every sample in your sample mapping file, plasmid only (if available), treatment only, control only (if available) ('all'\|'plasmid'\|'treatment'\|'control'). For example, if `--filter_type=all` and `--min_reads=30`, then for each guide, every plasmid/control/treatment sample must have at least a read count of 30 for that guide | 'all' |
| --filter_method | Revmove low count guides if the mean of the read counts from the sample(s) selected by `filter_type` is less than `--min_reads`, or require that every sample in `filter_type` is less than `--min_reads` ('mean'\|'all') | 'mean' |
| --min_reads | Guides with less than this many read counts (based on the `filter_method` and `filter_type`) will be excluded | 30 |

## Essential and non-essential genes

The parameters below are used for some quality control steps of the pipeline (which will not run if these files aren't provided) and BAGEL2. 

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --essential_genes | path to the essential genes file | null |
| --ess_gene_column_index | 1-based index of the gene column in the essential genes file | 1 |
| --no_ess_header | Header line is present in the essential genes file | true |
| --ess_delim | column delimiter in the essential genes file | "\t" |
| --nonessential_genes | path to the non-essential genes file | null |
| --noness_gene_column_index | 1-based index of the gene column in the non-essential genes file | 1 |
| --no_noness_header | Header line is present in the non-essential genes file | true |
| --noness_delim | column delimiter in the non-essential genes file | "\t" |

## Normalisation
The following parameters are used by the CRISPRcleanR step of the pipeline:

| Parameter | Description | Default |
| ------ | ------ | :------: |
| --normalisation_method | Normalisation method must be one of: none, crisprcleanr, mageck_median, mageck_total, mageck_control, bagel | mageck_median |

## LFC calculation
| Parameter | Description | Default |
| ------ | ------ | :------: |
| --lfc_method | Package used to generate log fold changes must be one of: none, crisprcleanr, bagel | bagel |