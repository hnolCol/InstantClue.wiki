In this section we collected frequently asked questions which can be of very different topics but can facilitate a quick introduction of InstantClue to new users. Here is an overview of the questions.

**FAQs**
  * [How can I save/load a session?]()
  * [What is a grouping and how can I use them to compare two groups (such as WT and KO)]()
  * [How to change change charts appearance (label size, font, ticks)]()
  * [How to plot a volcano plot?]()
  * [How to filter for categorical values such as Gene Ontologies?]()
  * [How can I subset Gene Ontology terms and visualise enrichments?]() 
  
# How can I save/load a session?




# Groupings

## What is a grouping?

Grouping describes multiple sets of column headers. Each set of column headers is refered to as a group. Therefore a grouping contains multiple groups. An example from proteomics: Quantification results of hundreds of proteins (features in rows) in different samples (columns) such as

| Protein ID     | WT_01      |  WT_02      | KO_01      | KO_02      |
| ----------- | ----------- | ----------- | ----------- |  ----------- |
| Protein1      |22.45      | 26.5      | 21.2     | 20.8     |
| Protein2   |  29.7   | 30.0   | 29.8  |30.3   |

A Grouping, lets call it **Genotype** would contain two groups: *WT* and *KO* as follows

```python
Genotype =   {
             KO : ["KO_01","KO_02"],
             WT : ["WT_01","WT_02"]
             }
```

The grouping tells the software which columns belong to one group. Hence it allows you to compare those groups (*WT* and *KO*) using tests like t-test. Additionally, if you have multiple factors such as _time_ and _genotype_ you can use N-way Analysis of Variance (ANOVA).


| Protein ID      | WT_0h_01      |  WT_0h_01      | WT_4h_01      | WT_4h_01      | KO_0h_01      |  KO_0h_01      | KO_4h_01      | KO_4h_01   |    
| ----------- | ----------- | ----------- | ----------- |  ----------- |  ----------- |  ----------- |  ----------- |  ----------- |
| Protein1      |22.45      | 23.5      | 25.2     | 26.8     |21.98   | 22.0   | 21.87  |22.0   |
| Protein2   |  29.7   | 30.0   | 29.8  |30.3   |28.7   | 31.0   | 30.1  |30.2   |

In this example, we have a _time_ factor with the levels 0h and 4 and a _genotype_ factor with the levels *WT* and *KO*. Therefore, two groupings would be required as indicated below.

| Grouping     | WT_0h_01      |  WT_0h_01      | WT_4h_01      | WT_4h_01      | KO_0h_01      |  KO_0h_01      | KO_4h_01      | KO_4h_01   |    
| ----------- | ----------- | ----------- | ----------- |  ----------- |  ----------- |  ----------- |  ----------- |  ----------- |
| Genotype      |WT      | WT      | WT     | WT     |KO   | KO   | KO  |KO   |
| Time   |  0h   | 0h   | 4h |4h   |0h   | 0h  | 4h  |4h   |

Some ANOVA designs (repeated measures) require another Grouping: _Subject_ or _Replicate_ to indicate which samples belong to each other. Please be re-directed to the ANOVA specific tutorial page for more information since ANOVA and comparison of groups is just one example of how to groupings can be used in Instant Clue. Let's now investigate how Groupings are annotated in Instant Clue. 

## How to annotate columns headers to groups 

> **Requirements**: You need to have a file loaded which contains columns of Numeric Floats. You can go the the main window menu and load the example _Tutorial02.txt_. Please read the [Load Files](https://github.com/hnolCol/instantclue/wiki/Load-files) tutorial page if you have problems in loading your file into Instant Clue. 

## How to visualise groupings in a plot. 

At the moment, groupings can be visualised in hierarchical clusterings, scatter-matrix, and correlation-matrix. 
However we will make other plot types available as fast as possible.  

## Comparing groups using a t-test.

All tests are available from the context menu (Numeric Floats) within the sub-menu *Groupings* (see image below). 

# How to plot a volcano plot? 

First let's define what a [volcano plot](https://en.wikipedia.org/wiki/Volcano_plot_(statistics)) is; Technically it is a scatter plot using the log transformed fold change (x-axis) versus -log 10 transformed p-value (y-value). A [p-value](https://en.wikipedia.org/wiki/P-value) is the probability of obtaining test results at least as extreme as the results actually observed, under the assumption that the null hypothesis is correct. In science, a t-test is often used to compare two groups. If the p-value is lower (often a cutoff of 0.05 is used) the more likely it is that there is a difference between the groups. A -log10 transformation is useful because it puts the "interesting area" (for example: between 0.0000000001-0.05 to 1.3 - 10) into a wider range. Hence, this transformation results in data points with low p values (highly significant) appearing toward the top of the plot. The x axis is the logarithm (base 2) of the fold change between the two conditions. The log2 of the fold change is used so that differences in both directions (down and up regulation) appear in equal distance from the center (0 - since log(1) = 0) . Visualisation of features in such way results in two regions of interest in the plot: those points that are found toward the top of the plot that are far to either the left- or right-hand sides. Those features are the most regulated ones and represent likely the (in context of omics) the biological significant features (proteins/genes).

Next let's explore how to plot a volcano plot in Instant Clue. 

### I want to calculate the pairwise comparison between groups in Instant Clue 


### I have already calculated the pairwise comparison between groups (for example: WT vs WT)


# How to change change charts appearance (label size, font, ticks)?

Instant Clue allows to change almost all settings for the appearance of the charts. The software uses the plotting library matplotlib. Therefore the Settings tab is called [matplotlib](https://matplotlib.org). Changing any of the parameters will affect all charts. 
Below is a figure that shows how to get to the Settings. Tip: Hover over the parameter name to get more information (tooltip). 

<img src="https://github.com/hnolCol/instantclue/blob/master/src/main/python/icons/matplotlibSettings.png" height="35%" width="35%">

# How to filter for categorical values such as Gene Ontologies?


# How can I subset Gene Ontology terms and visualise enrichments?

  
