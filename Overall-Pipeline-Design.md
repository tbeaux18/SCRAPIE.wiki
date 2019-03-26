# FatFly Single Cell RNA-seq Pipeline

1) Create sample sheet design template
* contains cell IDs, barcodes used, fastq paths, reference genome fasta path, annotation file path, library prep used
2) Create and pass the sample sheet into the sample sheet parser object
* object that will parse the sample sheet, log information and set up/create the necessary files used for the pipeline
3) run the appropriate files through the qc_wrapper.py that consists of cutadapt and then fastqc. (can add fastqc before hand as an option)
* Output will be log files to parse through to make sure thresholds are met, and information is logged, along with trimmed and QC'd fastq files.
* Need to set up handling of poor quality reads
4) whether in parallel, or linear, create STAR index with reference fasta file
5) create and pass the appropriate information into the zUMI config builder object
* output will be a zumi config file
6) pass the config file into zumi pipeline
* output will be expression matrix dge.rds file that will contain UMI and read counts for exons, introns, and exons+introns (exons+introns is most accurate for UMI collapsing)
7) QC and normalize the dge (consider various packages, most likely in R)
8) pass the cleaned and normalize matrix to clustering and then perform the differential expression analysis
9) return output files and a new file with annotated differentially expressed genes