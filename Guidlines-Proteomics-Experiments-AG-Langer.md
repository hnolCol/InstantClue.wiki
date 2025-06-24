
This page provides guidelines when analyzing proteomics experiments.

# Submission
This section covers briefly the submission process in the langer lab. 
Please discuss your experiments before the initial submission.
Sample submissions are handled in the MitoCube web application. Please visit https:/mitocube.age.mpg.com. You will receive a dataID (random string) as a unique identifier. 

General recommendations for whole cell proteome and mito enriched fraction experiments. 

1. Number of replicates: **`5`**
2. For cell culture experiments: Please use a 6cm dish, scrape cells in PBS, pellet them in a centrifuge, and freeze the pellet at -80°C.
3. Minimal amount: **`20 µg`** from tissues
4. Noteworthy, if you have samples prepared for SDS-PAGE/Western blot (e.g. in Laemmli buffer) we can also process them. But all samples/replicates must be prepared in the same way. 

> Please contact us if you plan to perform a pulseSILAC, SILAC or Phospho-, Gly-Gly remnant enrichment experiment. 

The MitoCube app will notify you when your samples were processed, measured, and analyzed using proteomics software such as MaxQuant, Spectronaut, or DIA-NN. 

# Content
1.  [Basic Statistics](https://github.com/hnolCol/instantclue/wiki/Guidlines-Proteomics-Experiments-AG-Langer#step-1-basic-statistics)
2.  [Groupings](https://github.com/hnolCol/instantclue/wiki/Guidlines-Proteomics-Experiments-AG-Langer#step-2-groupings)
3.  [Principal Component Analysis](https://github.com/hnolCol/instantclue/wiki/Guidlines-Proteomics-Experiments-AG-Langer#step-3-principal-component-analysis)
4.  [Volcanp plot](https://github.com/hnolCol/instantclue/wiki/Guidlines-Proteomics-Experiments-AG-Langer#step-4-volcano-plots)
5.  [Heatmapo](https://github.com/hnolCol/instantclue/wiki/Guidlines-Proteomics-Experiments-AG-Langer#step-5-heatmap)
6.  [1D Pathway Enrichment](https://github.com/hnolCol/instantclue/wiki/Guidlines-Proteomics-Experiments-AG-Langer#step-1d-enrichment)

# Analyzing and visualize data
In this section, we will focus on reporting the results and analyzing the data (first steps). The guidelines should help you to collect fundamental information about your proteomics data and present a standardized way of data presentation in the lab. For more sophisticated statistics and analysis steps, please contact us. 
Once you received the results file (usually named as YYYYMMDD_<ID>_<MitoCubeID>_basefile.xlsx), you can start using InstantClue or any other software. It is recommended to collect the graphs and statistics in a presentation. 
If you have never used InstantClue please take a look at the [GUI introduction](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface) and/or contact us for a brief introduction. 

## Useful Links

Before we start diving into the detailed guidelines to analyze proteomics data using Instant Clue, here is a collection of links that can help you in the analysis and interpretation of your omics data. 
* [Uniprot](https://www.uniprot.org) includes protein information such as GO annotations, sequences, SNPs as well as disease annotations, Alpha Fold structures, and many more. 
* [Human protein atlas](https://www.proteinatlas.org) - abundance / peptide information. 
* [Fireworks](https://bio.tools/fireworks) - co-essentiality analysis based on CRISPR screens.
* [PRIDE](https://www.ebi.ac.uk/pride/) Proteomics data repository including peptide information and MS spectra. You can also download raw files which can be reprocessed. 
* [Reactome](https://reactome.org) Pathway collection.


## Step 1. Basic Statistics

Please collect the following information on the first slide.

* **`Date`**
* **`Cell Type`** and **`Organism`** 
* Lysis conditions (if tissue, in case of the cell culture-based experiments, we perform the lysis). 
* **`Experimentator`** and **`Contact information`**

This information is required for a MitoCube submission and upon submission you will receive an email with key figures and information about your project, hence you can just take the information from the email. 

In the next slide, you may report key figures that you can extract from the result file. 

* Number of protein groups detected
* Number of protein groups quantified in each sample
* Number of protein groups quantified in all samples
* Number of MitoCarta 3.0 and MitoCop (Human) proteins detected/identified
* Number of significantly regulated protein groups in each pairwise condition (if multiple) or ANOVA significant.
* Number of significantly different MitoCarta protein groups (e.g. overlap between significant and MitoCarta 3.0) 


```Please find detailed instructions below for each statistic.```
<details>
<summary>Number of protein groups detected</summary>

**`Excel`**
The number of rows in your Excel table minus the number of headers equals the number of protein groups.
Alternatively, upload the data into InstantClue. Next to the data frame name, the dimension of the data is shown. The first number corresponds to the number of rows (e.g. proteins). Please note, that this is not applicable for files in which **peptides** are reported since there are likely duplicated protein group entries. Please note that counting the rows provides the number of proteins **groups**, not proteins. To obtain the number of proteins (e.g. unique Uniprot identifier, we first have to explode (separate cell content by ";" and create a new row for each Uniprot ID) in the Protein ID column and remove duplicates as shown below.

> Note, the standard number of protein groups quantified in a whole proteome experiment is about 8000-10000 from cell culture. The number decreases if tissue (such as heart, muscle) with a higher dynamic range is utilized. 


</details>

<details>
<summary>Number of protein groups quantified in each sample </summary>

**`Introduction`**

A protein group is quantified in a sample if its value is not zero or NaN in log2 transformed intensities. It is worth counting the number of quantified proteins in each sample to highlight the quality of the proteomics data and exclude any dramatic outlier (e.g. similar values for the number of quantified proteins across all samples indicate that sample processing and measurement were of constant quality across the complete dataset. Noteworthy, it also does not exclude the presence of outliers.)

**`Prerequisite`**

1. Result file containing log2 transformed intensities (usually in a range from 10-35, if the data contains a 0 or value greater than 10^5 it is unlikely that your data were log2 transformed. In that case, please select all intensity columns and go to **Value  Transformation** .. *Logarithmic* .. *log2*. 

**`Step-by-step`**

**`Boxplot Summary Data`**

The easiest way to get this number is to perform a boxplot analysis and extract the values from there. 
1. Drag & Drop the log2 LFQ intensity columns onto the numeric receiver box. 
2. Click on the boxplot icon on the right side (if not activated yet).
3. Rightclick in the chart and select **Boxplot data**
4. Noteworthy, you can use the context menu to copy the data into Excel. 

Conveniently, you also get more information about the log2 LFQ intensity distribution and the normalization (equal distribution across samples). If the distribution of some samples is very different from the rest, it would indicate that this might be an outlier.

**`Count valid values in columns`**

1. Select all log2 LFQ intensity columns
2. Right-click and find in the context menu: *Column operation* .. *Counting* .. *Count valid values in columns*
3. This will create a new data frame attached to the data frame selection. The name starts with 'Counts(fileName)'
4. Drag & Drop the column '#Valid' into the numeric receiver box and the column 'Column Names' into the categorical receiver box. 

**`Result`**
You can either just report the numbers in a table or you can plot the number of valid values in barplot as shown here:
The result should look like this (in this example: TutorialData02.txt using the count valid values function); the sample names on the x-axis and the number of valid values on the y-axis
<img src="https://github.com/hnolCol/instantclue/assets/24191910/bd882564-07bb-4927-846e-eaec8095ee0c" width="60%"/>

For sample numbers above 50, it is recommended to use a boxplot simply showing the distribution of the number of quantified proteins.

> It is expected that the number of quantified proteins varies between 150-300 protein groups throughout a project. If you find a strong outlier (more than 1000 protein groups from the median for example). Please use other analysis tools such as PCA or correlation matrix to investigate if this sample should be excluded from the analysis. 


</details>

<details>
<summary>Number of protein groups quantified in all samples</summary>


**`Introduction`**

A protein group is quantified in a sample if its value is not zero or NaN in log2 transformed intensities. The relative number of protein groups quantified in all samples versus the total number of protein groups (in at least one sample) provides a quick estimate of how *complete* your data is (referred to as *Data completeness*) which is often reported in proteomics studies to highlight that the identified significantly regulated protein groups are based on a high-quality dataset (e.g. many values were used to access the fold change and the p-value/FDR). 

**`Prerequisite`**

1. Result file containing log2 transformed intensities (usually in a range from 10-35, if the data contains a 0 or value greater than 10^5 it is unlikely that your data were log2 transformed. In that case, please select all intensity columns and go to **Value  Transformation** .. *Logarithmic* .. *log2*. 

**`Step-by-step`**


**`Filtering Rows Containing NaN in any Column`**

Delete all non-valid (e.g. NaN) containing rows and count the number.
1. Select all log2 LFQ columns (named as your samples) in the **Numeric Floats** data treeview. 
2. Right-click to open the context menu, and find the sub-menu **Filter** .. **NaN Filter (Rows)**..**Any==NaN** (**`Any`** indicates that any cell may contain a NaN, in contrast, **`All`** indicates that all cells must be NaN to filter out the specific row. 

Please note that the filtering will **delete** the rows and not create a new data frame, hence you might have to reload the data.
**`Counting valid values per row.`**
Alternatively, you can count the valid values per row using. This is not recommended for more than 30 samples:

1. Select all log2 LFQ columns
2. Find the context menu **Column Operation** .. **Counting* .. *Count valid values in row (Selection)* which create a new column in the Integer treeview. Named as *Count(sample1,sample2...)* containing the number of valid values in each row. 
3. Change the column type to *Categorical* to plot a categorical count plot by selecting the added column (Count(..)) and navigating in the context menu to *Column operation* .. *Change data type** .. *Categorical*.
4. Drag & drop the column into the categorical receiver box (make sure there is no column in the numeric receiver box). 
5. Investigate the count plot which provides detailed information about the quantification profiles

**`Result`**

Please report the number as _total number of protein groups_ / _protein groups quantified in all samples_. Usually, the fraction of full quantitative profiles should be around 70-80%. 

> **Newly added in version 0.12.1**. The new version provides a function by selecting log2 LFQ columns, then right-click to open the context menu: *Column operation* .. *Counting* .. *Count valid values in rows (Frequency)*, which will provide a frequency table of the number of valid values. Please check the example below using Tutorial Data 02.txt and *9* LFQ intensity columns.
>
> <img width="486" alt="image" src="https://github.com/hnolCol/instantclue/assets/24191910/41e9f393-3a2c-4b6b-9278-84019589b578">
>
>The table shows that 1345 (40.98%) protein groups were fully quantified (e.g. 9/9), while 790 (24.07%) protein groups had just a single value (e.g. quantified in a single sample). Please note that these data were derived from an immunoprecipitation experiment. For a whole proteome project, the values are expected to be much higher (around 80-90% fully quantified).


</details>


<details>
<summary>Number of MitoCarta 3.0 and MitoCop (Human) proteins detected</summary>

**`Filtering Rows Containing NaN in any Column`**

</details>

<details>
<summary>Number of significant MitoCarta protein groups (e.g. overlap between significant and MitoCarta 3.0)</summary>

**`Introduction`**

To identify the number of significantly regulated protein groups that are also part of the MitoCartao3.0 we are going to use the categorical countplot. The following requirements (prerequisite) are required to follow these steps. If they are missing in your table, please contact us. 

**`Prerequisite`**

1. Significant column that usually starts with "Significant .." containing a '+' sign for protein groups that are significantly changed at a certain FDR (usually 5%). 
2. MitoCarta 3.0 List that contains an indication if a protein of the protein group is part of the MitoCarta3.0 repository. 

**`Categorical Countplot`**
> The categorical count plot allows us to visualize the counts of categorical values. It consists of three different plots:
> 1. top barplot visualizing the counts of the categorical group given in the chart below.
> 2. Line-point plot providing the combination of categorical values. If a single categorical column is used, there will be only circles indicating the respective categorical value. 
> 3. right-bar plot visualizing the total group size of the categorical value in a specific column.

**`Step-by-step`**

1. Drag & drop the `Significant` column to the categorical receiver box. Make sure that there are no columns in the numeric receiver box.
2. Click on the categorical countplot on the right side if it does not show up automatically. The number of significantly regulated protein groups is visualized.
3. Drag & drop the MitoCarta 3.0 column to the categorical receiver box. 


**`Result`**

The result should look like this (desired results/numbers are indicated)

<img src="https://github.com/hnolCol/instantclue/assets/24191910/3405d662-a331-462f-8f18-71a824f0d26c" width = "850"/>

Please note that this analysis is not limited to the MitoCarta3.0 column but can be used for any categorical annotation columns. 



</details>



These basic statistics provide a first glance at the a) coverage of the proteome/mitoproteome b) the presence of outliers (if one sample has way fewer protein groups). 

## Step 2. Groupings

Before we go on, it is advisable to define some groupings. A grouping assigns Samples to a certain group (for example WT or KO, Control, Drug Treatment). You can find a detailed explanation in [this wiki](https://github.com/hnolCol/instantclue/wiki/Groupings).
It is advisable to save the groupings to JSON (please follow the instruction in the wiki link). Notably, the groupings are not bound to a specific dataset but are maintained. Hence the grouping name must be unique. 

## Step 3. Principal Component Analysis 

The principal component analysis (watch this [great youtube video](https://www.youtube.com/watch?v=HMOI_lkzW08) if don't know what a PCA is and does) is often utilized to obtain information on high dimensional datasets. The PCA identifies n-components that cover most of the variance in a dataset and hence provides a picture of the data in fewer dimensions without losing too much information (such as a 2D plot). In Instant Clue the PCA components names contain the percentage of explained variance in the component name (as an example: Component 0 (28%)). 

1. Select the log2 LFQ intensity columns
2. Find in the context menu - **Value transformation** .. **Dimensional reduction** .. **PCA Projection**

This will create a new dataset and adds the before-assigned groupings to the dataset which makes it very easy to label the chart now. 

1. Drag & Drop the first two numeric float column headers to the Numeric receiver box. 
2. Select **scatter plot** as the plot type. 
3. Drag & Drop **all the grouping names** (examples Genotype, Treatment) onto the color icon. 

> The PCA components are ordered by explained variance. Hence, if samples are separated on the x-axis based on a specific grouping (for example Genotype) while other groupings separate on the y-axis this indicates that the first grouping (x-axis, highest variance explained) has a greater impact on the proteome in comparison to the second grouping. 

Example follows...

The PCA analysis allows you to a) determine if your grouped samples cluster together, b) if there are outliers that separate from the rest of the samples of the same group and c) identify which grouping (Time, Genotype,...) has the biggest effect on the proteome. 

As an alternative, you can also perform a Linear Discriminant Analysis (LDA) which aims to maximize the variance between groups and is, therefore, a supervised method. Please see this [YouTube video](https://www.youtube.com/watch?v=azXCzI57Yfc) for an overview of the LDA technique. Noteworthy, LDA was introduced in version 0.12.1 and will utilize the currently selected grouping - please check if the version if you cannot find it (ContextMenu; **Value Transformation** .. **Dimensional reduction** .. **Linear Discriminant analysis**. We will expand the analysis for multiple groupings in the future. 

## Step 4. Volcano plots 

**`Introduction`**

A **volcano plot** is a 2D scatter plot using the log2 fold change as the x-axis and the -log10 p-value on the y-axis. The name originates from the fact the proteins that are strongly up- or down-regulated (high absolute log2 fold change) and have a low p-value (more significant) will appear in the top-left (down) and top-right(up) corners. While the volcano plot is an extremely powerful tool to visualize a pairwise comparison it is in general limited to two conditions (e.g. KO vs WT). You can combine multiple volcano plots to incorporate multiple comparisons, however for the illustration of numerous conditions it is not suited.


In your baseFile Excel file, you will find the pairwise comparisons usually consisting of 4 columns (usually identifiable by a block of colors). These columns get the suffix with the comparison, for example, KO_WT => meaning log2(KO/WT). Hence a log2 fold change below 0 means that the value in WT is higher (the ratio KO/WT is below 1) indicating the protein is down-regulated in KO compared to WT. Conversely, a log2 fold change above 0 would indicate upregulation in the KO condition. 
Columns you should find in your baseFile: 
* **`-log10 p-value`** 
* **`q-value`** (local FDR, which allows you to define the FDR cutoff)
* **`log2FC`** the log2 fold change, please note that this column is sometimes called Difference instead of log2FC. Since the LFQ intensities are transformed into log2 space, to calculate the fold change we actually use the difference due to the log rule: log(a) - lob(b) = log(a/b). Below, you can find a table with common linear - log2 fold change conversions.
* **`T-test statistics`** (the statistic to calculate the p-value). 

For a volcano plot, we will use the -log10 p-value as well as the log2FC column. 
Please see below a table converting **linear scale** vs **log2 scale**.

| linear fold change      | log2 fold change |
| ----------- | ----------- |
| 5      | 2.32       |
| 4   | 2        |
| 3   | 1.58        |
| 2   | 1        |
| 1   | 0        |
| 0.5  | -1        |
| 0.33  | -1.58        |
| 0.25  | -2        |
| 0.2  | -2.32        |

It is highly recommended to always report and plot log2 fold changes due to the fact that they are centered around zero and up- and down-regulation have the same distance to a fold change of 1 (e.g. log2FC = 0).
Before, we move on to actually plotting a volcano plot, a short introduction about the False discovery rate. It is of particular importance, that you label significant proteins in your volcano plot by a FDR cutoff. Controlling for an FDR (q-value) is important due to the fact that we perform a test for significant (e.g. t-test, SAM statistics) thousands of times and run into the so-called [multiple testing problem](https://en.wikipedia.org/wiki/Multiple_comparisons_problem). For example, if 1000 independent tests are performed, each at level α = 0.05, we expect 0.05 × 1000 = 50 significant tests to occur when all null hypotheses are true. You can test this yourself, by generating a 1000 (rows) x 6 (columns) random (function rand()) matrix in Excel and testing each row (first three rows vs last rows) using a t-test. You will find that 0.05 * 1000 rows will have a p-value below 0.05.
> Noteworthy, the False discovery rate (FDR) is defined as the expected percentage of false positives among all the claimed positives.

The FDR is calculated based on a permutation-based approach indicating that the group labels (e.g. KO vs WT) are permutated from which a null distribution is derived. 

**`Step-by-step`**

**`Volcano-plot mode (Scatter plot)`**#

The volcano plot mode can be activated using the context menu of a scatter plot (right-click on the chart). The reason why it was introduced is that even though you can plot various scatter plots next to each other, the color and size encoding cannot be different for individual plots. Hence you can specify the significance columns (containing a '+' sign for significance) for all scatter plots (or their combinations by dragging multiple significant columns leading to complicated legends especially if combined with other information such as the MitoCarta3.0 repository).
Hence the volcano plot mode offers:

* Setting a significant column (must contain the significance string definable in Settings, by default '+') for each scatter plot individually.
* X axis is centered by default around 0 
* Define additional color columns (e.g. columns used to color the points such as MitoCarta3.0)


## Step 5. Heatmap 

The heatmap is a great tool to visualize multiple conditions. In almost all cases, the rows are normalized to a mean of zero and unit variance ([Z-Score](https://en.wikipedia.org/wiki/Standard_score)). This means that the mean of each row is equal to zero and that a Z-Score of 1 indicates that it is 1 x variance away from the mean. While this normalization is very powerful (otherwise the heatmap would likely not show the change in the samples but rather the abundance of proteins), it is important to note that it **impossible to calculate and visualize the actual fold change** using Z-Scores. This means that depending on the variance protein groups with marginal change can have the same Z-Score as proteins with great folder changes. 
To illustrate, we have plotted here two genes with G1( log2 fold change > 5) and G2( log2 fold change < 0.3) as a boxplot using the log2 intensity. On the right side, a heatmap using the Z-Score normalized values. 
![image](https://github.com/hnolCol/instantclue/assets/24191910/30a25210-5c45-4b88-8816-e6272725421b)

Notably, the Z-Score color code is almost identical to each other even though the fold changes are very different. Therefore, keep in mind that due to the Z-Score Normalization, proteins of the same direction are grouped together but this is not based on the fold change (e.g. the strength of the regulation). If you are interested in showing the fold change this can also be done by using a normalization to a specific group (for example wild-type control). However, in the case of numerous groupings (Genotype and Treatment) it might be challenging to select an appropriate group. 




### Should I filter the data before plotting the heatmap? 

In general, yes. Showing the heatmap with all identified proteins is in our view rarely useful. Since only a fraction of the proteins is regulated (usually about 10-20%) you would display 80% non-interesting information in the heatmap. 
Hence, you should filter based on the question you have and based on the criteria a protein has to fulfill to be a potential candidate. 
here are some ideas and examples. In general aim for a maximum of 200-300 rows in a heatmap. 

> We do **not** recommend filtering directly for MitoCarta3.0 proteins but rather first check how all proteins behave based on the required criteria and then you may filter for mitochondrial proteins. 

1. ANOVA significance (What kind of proteins are regulated in any of the conditions?)  
2. 2W ANOVA - Interaction p-value. If you have multiple groupings, an N-WAY ANOVA (or equivalent model to incorporate multiple groupings) should be calculated. Let's assume you have a Genotype Grouping (WT vs KO) and a Treatment (CTRL vs DRUG) and you would like to find out which proteins do behave differently to the treatment depending on the genotype. The interaction p-value (Genotype * Treatment) below a certain threshold (for example 0.01) yields a list of proteins which can then be displayed in a heatmap. 
2. Significant hits in a pairwise comparison. (Please note that in a case of a _simple_ KO vs WT dataset, we highly recommend using the _log2-FC-normalization_ strategy, see below) instead of a Z-Score-based normalization. 
3. In general, in the case of the existence of a single grouping (e.g. just _Genotype_ **or** just _Time_), we suggest using the log2-normalization strategy. 
4. Specific regulation criteria based on biological assumptions (e.g. up & significant in one condition but not significant in another condition). Please check the [filtering](https://github.com/hnolCol/instantclue/wiki/Filtering) wiki for technical details.

### Normalization 


<details><summary>Z-Score</summary>

**`Introduction`**

Z-Score normalization (Standard Scaling), also called unit variance, refer to a normalization that transforms the mean of a data array to zero and scales the data to unit variance. Hence, a Z-Score of 1 indicates that this value is 1 unit variance away from the mean, while a Z-score of -2 equals a value that is 2 unit variances smaller than the mean of the original data. The formula is:
z = (x - u) / s (s = standard deviation, u = mean). For hierarchical clustering, the data rows are often scaled by Z-Score. 

**`Step-by-step`**

To perform a Z-Score transformation, follow the steps:
1. Select the columns you would like to transform. 
2. Right-click and find **Value Transformation** .. **Normalization (Row)** .. **Standardise (Z-Score)**. New columns containing the Z-Score transformed values are added to the dataset if you did not enable the **In place value transformation**. (Context menu). 

> **Importantly**, once you calculated the Z-Score it is impossible to transform back to the original data **and** you should show never show only a part of the data (e.g. not all columns that were used to calculate the Z-Score since the mean would not equal zero!!). 

3. Drag and Drop the columns containing the Z-scores to the **Numeric Receiver Box** and select the **heatmap**.

> Tip, in general, we recommend using the in-place transformation, because it allows you to easily display the groupings that were defined in Step 2. However, it is important to note that it will overwrite the data and you cannot go back at the moment. However, you can just reload the dataset and the groupings will be transferred. 

</details>
<details><summary>log2FoldChange</summary>

**`Introduction`**

In this normalization strategy, we are focusing on displaying the log2 fold change by normalizing each row to the median of a specific group. The input for the heatmap is the log2 LFQ intensity matrix (labeled as your samples). Then we normalize all data to the median of a certain group (for example WT-Control) for each row by subtracting each value in a row by the row median of that group. This will yield a matrix that consists of log2-fold changes to the specific group. (Of note, due to the log2 LFQ intensities and the log rule: log(a) - log(b) = log(a/b), the subtraction results in the log2 fold change. In more detail, assume the following table with three WTs and three samples for KO. First, we calculate the Median of WT-Ctrl for each row. Then, from each value subtract the median. The values that were used to calculate the median (e.g. the normalization value) should be close to 0. Please note that this normalization strategy, similar to the Z-Score normalization, is independent of the initial abundance value (log2 LFQ intensity). 

|Protein|WT-Ctrl_01|WT-Ctrl_02|WT-Ctrl_03|KO1_01|KO1_02|KO1_03|**Median WT-Ctrl**|norm_WT-Ctrl_01|norm_WT-Ctrl_02|norm_WT-Ctrl_03|norm_KO1_01|norm_KO1_02|norm_KO1_03|
|-------|----------|----------|----------|------|------|------|--------------|---------------|---------------|---------------|-----------|-----------|-----------|
|P1     |10.20     |11.2      |10.5      |14.2  |15    |14.6  |**10.50**         |\-0.30         |0.70           |0.00           |3.70       |4.50       |4.10       |
|P2     |12.20     |13.1      |12.5      |13.2  |12    |12.3  |**12.50**         |\-0.30         |0.60           |0.00           |0.70       |\-0.50     |\-0.20     |
|P3     |22.23     |23        |21.8      |18.2  |18.5  |18.9  |**22.23**        |0.00           |0.77           |\-0.43         |\-4.03     |\-3.73     |\-3.33     |
|P4     |29.30     |29.23     |29.89     |30.2  |31    |30.8  |**29.30**         |0.00           |\-0.07         |0.59           |0.90       |1.70       |1.50       |
|       |          |          |          |      |      |      |              |               |               |               |           |           |           |


**`How to perform the normalization in Instant Clue.`**

`Using the row-wise calculations dialog`

Please note that the "Value transformation in place" options does not have any affect on the calculations performed here even though it would be possible and might change in the future. 

1. Decide on a normalization group (for example CTRL, 0H)
2. Select **all log2 LFQ columns** including the control column that you would like to use for the heatmap. Noteworthy, compared to the Z-Score you do not have to recalculate the the normalized values if you leave some samples out except when you remove columns that are in the group that should be used for normalization. 
3. Use the **Row wise calculation** from the context menu as shown below

<img src="https://github.com/hnolCol/instantclue/assets/24191910/eebdf902-d440-4197-9e88-255e0c836b74" width=40% />

4.  A dialog window will appear showing all the selected columns in a table. Moreover, you can pick from a variety of metrics including mean, medians and operators such as **subtracting** and **division**. 
5.  Select **Subtracting** as the operator.
6.  Find **Median** and click on select, and select the column names that are part of the control group.
7.  Click on the little + sign to assign the median selection to the selected columns, please select **use for all** since we want to subtract the median of the control group from **each column**. 

`Using the Normalization(row) - to specific group`




**`Challenges`**

In the case of multiple groupings and groups (e.g. Treatment, Genotype) it is quite tricky to pick a suitable normalization value. You can in principle use multiple normalization groups (for example WT-ctrl and KO-Ctrl, when you have a treatment grouping in addition) but then you will lose the information between WT and KO Ctrls since they will both be normalized to their medians. In addition, labeling that in a heatmap might be challenging. In general, all values in a heatmap should be normalized in the exact same way to make the colors in the different columns comparable. 



</details>


### Colorpalettes

Please use two-color scales (e.g. Blue-White-Red) for centered data such as fold changes, Z-Scores and one-colors scales (e.g. Blues) for non-centered data such as intensity or -log10 p-values. The Blue(low)-white(0)-red(high) is the standard color pallete in Instant Clue and the lab. 


## Step 1D Enrichment

### Introduction 

Please cite the [original paper](https://pubmed.ncbi.nlm.nih.gov/23176165/) if you are using the 1D enrichment technique. It aims to identify systematically changed groups of proteins/features. In the case of proteomics, the groups are defined by a certain categorical annotation such as pathways (for example; Glycolysis) or a localization (for example; all proteins of the inner mitochondrial membrane). This systematic change/shift can be tested for in a variety of columns, exemplary log2 fold changes, intensities, and -log10 p-value. Most cases will be applied to log2 fold changes and the result helps to answer questions like: What are the systematic up or down-regulated pathways? Is there a systematic shift in all mitochondrial proteins? 

> Please note that the 1D enrichment on a log2 fold change would fail to identify pathways if Half of the proteins are up and the other half is down-regulated because it is not considered a systematic (e.g. all up / down) shift. For such enrichment tests, please visit the Fisher enrichment test section. 

The U-test can be performed using different alternatives (two-sided, greater, smaller). It is recommended to use two-sided (default) to identify systematic up- and down regulations. 

### Output Columns

The output columns explained:
* **numericColumn**: the column that was used for testing
* **categoricalColumn**: the column from which the category was extracted. Only relevant if you have more than one categorical column selected
* **category**: the name of the category (GOTerm, MitoPathway)
* **U-statistic**: U-statistic
* **P-value**: p-value from a U-test
* **-log10 p-value**: The p-value in -log10 scale.
* **Adj. p-value**: FDR adjusted p-value
* **categorySize**: the number of proteins annotated by the specific term
* **categorySize(noNaN)**: same as above but filtered for NaN
* **mean**: The average of the values in a numeric column (e.g. log2 FC) for the rows/features annotated by the specific term
* **median**: as above but median 
* **stdev**: standard deviation of the numeric values in the group.
* **difference(toRest)**: Difference between the numeric values between the annotated group vs the rest
* **labels**: values extracted from the “label-column” 


### Visualizing the results 





















