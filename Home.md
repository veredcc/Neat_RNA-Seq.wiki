# Vered_RNA-Seq Tutorial

## General

It is assumed RNA-Seq raw counts per gene per sample are already available, e.g. from RSEM.

The user has to provide three files related to the samples:
1. Location of count file per sample
2. Experiment design (sample meta-data / sample groupings)
3. Contrasts (which comparisons to carry out among sample groups)

Gene-level annotation should be prepared once per organism, or, in the case of an organism without a known genome, once per _de-novo_ transcriptome assembly.

Each RNA-Seq project will have its own directory, and the user may run several rounds of analyses on the same project. The results of each round will be stored in a dedicated subdirectory.

## Preparations

### Gene-level annotation

Start with species-specific gene-level annotation. You may prepare the annotation in a separate directory, and then copy the results to a subdirectory in the project directory. 

For organisms with a known genome that are available in Ensembl, you may use the two scripts:
* Retrieve_annotation_1.0.R
* Retrieve_KEGG_annotation.pl

For organisms without a known genome, you may use the trinotate result file and the script Retrieve_KEGG_annot_nonmodel_org.pl

Note: the Retrieve_annotation_1.0.R script retrieves the data directly from the AnnotationHub database.
The perl scripts use data that was downloaded or prepared manually. Instructions are available inside the scripts. Except for the KAAS results, all data may also be retrieved using R from AnnotationHub, KEGG Rest, BioMart etc.

Prepare the data any way you wish. The important thing is that the .tab files, which are required for GO and KEGG enrichment analyses, will have the following format:

KEGG_pathway2gene.tab

> v1	index
> map00010	Cq_eye|TRINITY_DN101478_c0_g1
> map00010	Cq_eye|TRINITY_DN10259_c5_g1
> map00010	Cq_eye|TRINITY_DN10322_c0_g1
> map00010	Cq_eye|TRINITY_DN103626_c0_g1

KEGG_pathway2name.tab

> pathway	info
> map01100	Metabolic pathways
> map01110	Biosynthesis of secondary metabolites
> map01120	Microbial metabolism in diverse environments
> map01200	Carbon metabolism

GO2gene_BP.tab, GO2gene_MF.tab, GO2gene_CC.ta.

> GO	Gene
> GO:0006139	ENSMUSG00000118991
> GO:0006139	ENSMUSG00000028518
> GO:0006139	ENSMUSG00000087598
> GO:0006139	ENSMUSG00000022708

GO2name_BP.tab, GO2name_MF.tab, GO2name_CC.tab

> GO	Term
> GO:0006139	nucleobase-containing compound metabolic process
> GO:0006163	purine nucleotide metabolic process
> GO:0006725	cellular aromatic compound metabolic process
> GO:0006753	nucleoside phosphate metabolic process

### Create a directory for the project

For each project, create a directory containing:
* a subdirectory with counts data (e.g. "RSEM_results", with sample_name.genes.results files)
* a subdirectory with the annotation data (e.g. "Func_annot_data")
* the R scripts 
