
This page provides guidelines when analyzing proteomics experiments.

## Submission
This section covers briefly the submission process in the langer lab. 
Please discuss your experiments before the initial submission.
Sample submissions are handled in the MitoCube web application. Please visit https://app.mitocube.com.You will receive a dataID (random string) as an unique identifier. 

General recommendations for whole cell proteome and mito enriched fraction experiments. 

1. Number of replicates: 5
2. For cell culture experiments: Please use a 6cm dish, scrape cells in PBS, pellet them in a centrifuge, and freeze the pellet at -80°C.
3. Minimal amount: 20 µg from tissues
4. Noteworthy, if you have samples prepared for SDS-PAGE/Western blot (e.g. in Laemmli buffer) we can also process them. But all samples/replicates must be prepared in the same way. 

> Please contact us if you plan to perform a pulseSILAC, SILAC or Phospho-, Gly-Gly remnant enrichment experiment. 

The MitoCube app will notify you when your samples were processed, measured, and analysed using proteomics software such as MaxQuant, Spectronaut, or DIA-NN. 


## Analyzing and reporting the results 
In this section, we will focus on reporting the results and analysis them (first steps). For more sophisticated statistics and analysis steps, please contact us. 
Once you received the results file (usually named as YYYYMMDD_<ID>_<MitoCubeID>_basefile.xlsx), you can start using InstantClue or any other software. It is recommended to collect the graphs and statistics in a presentation. 

### Basic Statistics

Please collect the following information on the first slide.

* Date 
* Cell Type and Organism 
* Lysis conditions (if tissue, in case of the cell culture-based experiments, we perform the lysis). 
* Experimentator and Contact

This information is required for a MitoCube submission and upon submission you will receive an email with key figures and information about your project, hence you can just take the information from the email. 

In the next slide, you may report key figures that you can extract from the result file. 

* Number of protein groups detected
* Number of protein groups quantified in each sample
* Number of protein groups quantified in all samples
* Number of MitoCarta 3.0 and MitoCop (Human) proteins detected

* Number of significantly regulated protein groups in each pairwise condition (if multiple) or ANOVA significant.
* Number of significant MitoCarta protein groups (e.g. overlap between significant and MitoCarta 3.0) 

Please find details instructions below for each statistic. 

<details>
<summary>Number of protein groups detected</summary>
The number of rows in your Excel table minus the number of headers. 
Alternatively, upload the data into InstantClue. Next to the data frame name, the dimension of the data is shown. The first number corresponds to the number of rows (e.g. proteins). Please note, that this is not applicable for files in which peptides are reported since there are likely duplicated protein group entries.

Please note that counting the rows provides the number of proteins **groups**, not proteins. To obtain the number of proteins (e.g. unique Uniprot identifier, we first have to explode (separate cell content by ";" and create a new row for each Uniprot ID) in the Protein ID column and remove duplicates as shown below.

</details>



<details>
<summary>Number of protein groups quantified in each sample </summary>

The easiest way to get this number is to perform a boxplot analysis and extract the values from there. Conveniently, you also get more information about the log2 LFQ intensity distribution. 

</details>

<details>
<summary>Number of protein groups quantified in all samples</summary>
Delete all non-valid (e.g. NaN) containing rows and count the number.
1. Select all log2 LFQ columns (named as your samples) in the **Numeric Floats** data treeview. 
2. Right-click to open the context menu, and find the sub-menu **Filter**..**NaN Filter (Rows)**..**Any==NaN** (Any indicates that any cell may contain a NaN, in contrast, All indicates that all cells must be NaN to filter out the specific row. 

Please note that the filtering will delete the rows and not create a new data frame, hence you might have to reload the data.
Alternatively, you can count the valid values per row using:

1. Select all log2 LFQ columns
2. Find the context menu **Column Operation**..**Counting*..*Count valid values in row (Selection)* which create a new column in the Integer treeview. Named as *Count(sample1,sample2...)* containing the number of valid values in each row. 
</details>


These basic statistics provide a first glance at the a) coverage of the proteome/mitoproteome b) 
























