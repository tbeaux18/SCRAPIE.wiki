# Single cell RNA-seq Analysis Pipeline Sample Sheet Tutorial

## Important Information

* Sample sheet must be saved as SampleSheet.csv in root directory that contains all files as mentioned on the main README.
* Sample sheet can only be used with CEL-Seq2 library prepped cells.
* Future developments will expand the sample sheet use to begin at various steps in the pipeline.

## Sample Sheet descriptions

### HEADER INFORMATION
![Header](https://github.com/tbeaux18/FatFlies_scRNA/blob/master/sample_sheet_images/sample_sheet_header.png)

* Paths must start with /pipeline/
* The base filename must match exactly

### ZUMI INFORMATION
![ZUMI](https://github.com/tbeaux18/FatFlies_scRNA/blob/master/sample_sheet_images/sample_sheet_zumi.png)

* Warning: Relaxing the thresholds may cause STAR to error out due to junction limit
* * Currently is set to 3,000,000, but may be dependent on the server's memory limit 

### DIFFERENTIAL EXPRESSION
![DIFF_EXP](https://github.com/tbeaux18/FatFlies_scRNA/blob/master/sample_sheet_images/sample_sheet_diff_exp.png)

* Must include quotes and a comma to separate experiment groups

### ADAPTER INFORMATION
![ADAPTERS](https://github.com/tbeaux18/FatFlies_scRNA/blob/master/sample_sheet_images/sample_sheet_adapter.png)

* Leave these sequences as default for CEL-Seq2 libraries

### CELL DATA
![DATA COLUMNS](https://github.com/tbeaux18/FatFlies_scRNA/blob/master/sample_sheet_images/sample_sheet_data_columns.png)

* Leave columns as is, but we can include the option of adding more columns to the sample sheet as needed
* Not suited for complex experimental designs to perform differential expression
* Cell Data Example below

![DATA EXAMPLE](https://github.com/tbeaux18/FatFlies_scRNA/blob/master/sample_sheet_images/sample_sheet_data_example.png)