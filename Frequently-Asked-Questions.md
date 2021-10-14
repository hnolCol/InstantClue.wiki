In this section we collected frequently asked questions which can be of very different topics but can facilitate a quick introduction of InstantClue to new users. Here is an overview of the questions.

**FAQs**
  * [How can I save a session?]()
  * [What is a grouping and how can I use them to compare two groups (such as WT and KO)]()
  * [How to change change charts appearance (label size, font, ticks)]()
  * [How to plot a volcano plot?]()
  * [How can I subset Gene Ontology terms and visualise enrichments?]() 
  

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

## 


  
