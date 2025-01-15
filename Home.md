# Neat_RNA-Seq Tutorial

## General

It is assumed that RNA-Seq raw counts per gene per sample are already available, e.g. from RSEM.

The user has to provide three files related to the samples:
1. Location of counts file per sample
2. Experiment design (sample meta-data), specifying the different ways samples can be grouped according to biological and batch effects.
3. Contrasts, specifying which comparisons to carry out among sample groups.

Gene and functional annotation should be prepared once per organism, or, in the case of an organism without a known genome, once per _de-novo_ transcriptome assembly.

Each RNA-Seq project will have its own directory, and the user may run several rounds of analyses on the same project. The results of each round will be stored in a dedicated subdirectory.

## Preparations

### Gene annotation

Instructions and scripts for preparing annotation files are available at [Neat_Annotation](https://github.com/veredcc/Neat_Annotation)

The annotation files are typically prepared once per organism or transcriptome assembly and should be updated periodically to ensure they remain up to date.

In short, The prepared files are of two types, according to their purpose:
1. Descriptive Annotation Files: These files contain detailed annotations for each gene or protein ID. The annotations are displayed in result tables (e.g., Excel files) and visualizations.
2. Files for Enrichment Analyses: These files are formatted specifically for enrichment analyses, such as over-representation analysis and Gene Set Enrichment Analysis (GSEA) against gene ontology (GO), KEGG or other functional themes.

### Create a directory for the project

For each project, create a directory containing:
* A subdirectory (e.g. "RSEM_counts") with counts data files (e.g. "sample_name.genes.results" files)
* A subdirectory (e.g. "Func_annot_data") with the functional annotation data 
* The R scripts Neat_RNA-Seq_1.0.Rmd, Functions_for_Neat_RNA-Seq_1.0.Rmd, Functions_for_clustering_and_enrichment_1.0 and Global_parameters.R
* The gene annotation file (e.g. from BioMart or Trinotate)
* Files describing the experiment and the required analysis as in the examples below:
1. Location of the count files (e.g. "Count_file_location.txt")
```
Sample	File
A_02_L2	RSEM_counts/02.L2.genes.results
A_03_L3	RSEM_counts/03.L3.genes.results
A_04_L4	RSEM_counts/04.L4.genes.results
A_05_L5	RSEM_counts/05.L5.genes.results
A_06_L7	RSEM_counts/06.L7.genes.results
A_07_L8	RSEM_counts/07.L8.genes.results
A_08_H1	RSEM_counts/08.H1.genes.results
A_09_H2	RSEM_counts/09.H2.genes.results
A_10_H3	RSEM_counts/10.H3.genes.results
A_11_H4	RSEM_counts/11.H4.genes.results
A_12_H5	RSEM_counts/12.H5.genes.results
A_13_H7	RSEM_counts/13.H7.genes.results
A_14_R1	RSEM_counts/14.R1.genes.results
A_15_R2	RSEM_counts/15.R2.genes.results
A_16_R3	RSEM_counts/16.R3.genes.results
A_17_R4	RSEM_counts/17.R4.genes.results
A_18_R5	RSEM_counts/18.R5.genes.results
A_19_R6	RSEM_counts/19.R6.genes.results
A_20_R7	RSEM_counts/20.R7.genes.results
A_21_R8	RSEM_counts/21.R8.genes.results
```
2. Experiment design (e.g. "Experiment_design.txt")
```
SampleID	Treatment	Batch
Ad_02_L2	1.L	A
Ad_03_L3	1.L	A
Ad_04_L4	1.L	B
Ad_05_L5	1.L	B
Ad_06_L7	1.L	B
Ad_07_L8	1.L	B
Ad_08_H1	2.H	A
Ad_09_H2	2.H	A
Ad_10_H3	2.H	A
Ad_11_H4	2.H	B
Ad_12_H5	2.H	B
Ad_13_H7	2.H	B
Ad_14_R1	3.R	A
Ad_15_R2	3.R	A
Ad_16_R3	3.R	A
Ad_17_R4	3.R	B
Ad_18_R5	3.R	B
Ad_19_R6	3.R	B
Ad_20_R7	3.R	B
Ad_21_R8	3.R	B
```
The first column should be called "SampleID" and the data should match the sample names in the count file locations file. The other columns (one ore more) may contain any sample meta-data you like, such as biological groups, batches, patient IDs etc.

3. Contrasts (e.g. "Contrasts.txt")
```
Contrast_name	Factor	Numerator	Denominator
H.vs.L	Treatment	2.H	1.L
R.vs.L	Treatment	3.R	1.L
R.vs.H	Treatment	3.R	2.H
```
Contrast_name may be any name you choose for the contrast. Factor should match the relevant column name from the experiment design file. Numerator and Denominator should match values (e.g. biological groups) in that factor column.

## Specify analysis-specific parameters

Edit the script "Global_parameters.R" to specify the specific parameters and input files for the current round of analysis. It is recommended to use the "outline" feature in R studio to navigate through the script sections.

For each round of analysis, you may create a new "Global_parameters.R" file. Give it a new file name, and make sure that the Neat_RNA-Seq_1.0.Rmd script uses the new name in the `source ("Global_parameters_filename.R")` command.

It is recommended that the `project_name` parameter is the same in all analysis rounds in the current project and the `analysis_round` parameter specifies a unique name for the current analysis. The other parameters are explained within the script.

Different analysis rounds may use different Experiment design or Contrasts files, therefore you may rename these files in each round, and specify the name in the "Input files and directories" section of the "Global_parameters.R" script.

The results of each analysis round will be written to a subdirectory whose name is composed of the "project_name" and "analysis_round" parameters.

## Execute analysis

Analysis is executed using the Neat_RNA-Seq_1.0.Rmd script. It is recommended to run the analysis chunk by chunk, while ignoring irrelevant chunks. This also allows you to evaluate the QA visualizations and the analysis results on the go, modify the script or the parameters accordingly, and rerun new rounds until you are satisfied with the results.

Use the "outline" feature in R studio to easily navigate through the script sections.


