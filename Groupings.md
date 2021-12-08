Next, we will explore how you can use groupings in Instant Clue to perform statistical tests and to highlight groupings in certain charts/graphs. 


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

To annotate grouping(s) you can either go the context menu in the Numeric Floats Tree view or use the data frame option. Both options are illustrated below in the image. 



Once the dialog opened. use drag & drop of the column headers into the respective groups. You have to provide a name for the grouping which must be unique. Even though this procedure works smoothly for small groups, a more efficient way is to use the column headers to identify groups. This we will explore below. 

### String splitting to identify groups

Let's assume you have the following column names in your data: 

```python
columnNames = ["WT_01","WT_02","KO_01,"KO_02"]
```

then the groups WT and KO can be extracted by

* Select the four column headers (WT_01 - KO_02)
* Right-click - context menu and select **Group by split string**
* A dialog window opens allowing you to set the following parameters
    * _splitString_ the string to split on. In the example above using "_" as a splitString results in the split of WT_01 into "WT" and "01"
    * _splitFrom _ from which direction the split should start. See below under maxSplit for more information.
    * _index_ the index to select the group from. Again in our example for WT_01 using "_" as the splitString results in ["WT","01"] using the index 0 would result in "WT". 
    * _maxSplit_ The number of splits to perform. This is particular interesting for more complicated splits and an example is provided below.
    * _remove N from right _ Remove N characters from the right after splitting. 

The process can be summarised as:

```python
columnNames = ["WT_01","WT_02","KO_01,"KO_02"]
#split on splitString "_"
splits = [ ["WT","01"],  ["WT","02"],  ["KO","01"],  ["KO","01"]]
#select on index 0 
groups = ["WT","WT","KO","KO"]
#form groups:
grouping = {
        "WT" : ["WT_01","WT_02"],
        "KO" : ["KO_01,"KO_02"]
        }

#assume you enter index 1 you would get the following result
grouping = {
        "01" : ["WT_01","KO_01"],
        "02" : ["WT_02,"KO_02"]
        }
```

Now let's dive into more complicated groupings, which will be illustrated as above using such examples.
In the example we have two genotypes (KO and WT), somer treatment (ctrl,treat1) as well as time points (2h,4h) and replicate (01,02) using the default settings (except for varying index) gives us the different groupings by one-click procedure. 
```python
columnNames = ["WT_ctrl_2h_01","WT_ctrl_2h_02",         
               "WT_ctrl_4h_01","WT_ctrl_4h_02",            
               "KO_ctrl_2h_01","KO_ctrl_2h_02",             
               "KO_ctrl_4h_01","KO_ctrl_4h_02",             
               "WT_treat1_2h_01","WT_treat1_2h_02",              
               "WT_treat1_4h_01","WT_treat1_4h_02"
               "KO_treat1_2h_01","KO_treat1_2h_02",
               "KO_treat1_4h_01","KO_treat1_4h_02"]
#split on splitString "_"
splits = [ ["WT","ctrl","2h","01"],  ...  ["KO","treat1","4h","02"]]
#select on index 0 would give the genotype groups
groups = ["WT","WT",.....,"KO","KO"]
#select on index 1 would give the treatment groups
groups = ["ctrl","ctrl",.....,"treat1","treat1"]
#subsequently using index 2 would give times
```
Now we want to have a grouping that combines two factors (e.g. genotype and treatment). To do so, we make use of the splitFrom and maxSplit parameters. splitFrom we set to "right" and maxSplit to 2. Lets see what happens:

```python
#we split two times coming from the right, therefore at the replicate and 
#timepoints but since we reached the max number of splits (2) the genotype and treatment factors are not further split. 
splits = [["WT_ctrl","2h","01"], ["KO_treat1","4h","02"]]
#form groups using index 0
grouping = {
        "WT_ctrl" : [...],
        "KO_ctrl" : [...],
        "WT_treat1" : [...],
        "KO_treat1" : [...]
        }
```

This works however only for factors/groups that are adjacent to each other. If you name the headers suitable for group extraction, you can safe a lot of time.


## Save groupings

If you save a complete Instant Clue session, the groupings will also be saved and are available upon loading the session. 
Additionally, groupings can be saved to a json file which allows for loading the grouping (includes associated color map) into other sessions. This only works if the column headers have the exact same names (e.g. saved groups and in file)

## How to visualise groupings in a plot. 

At the moment, groupings can be visualised in hierarchical clusterings, scatter-matrix, and correlation-matrix. 
However we will make other plot types available as fast as possible.  

## Comparing groups using a t-test.

All tests are available from the context menu (Numeric Floats) within the sub-menu *Groupings* (see image below). 


