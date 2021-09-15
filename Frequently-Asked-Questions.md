In this section we collected frequently asked questions which can be of very different topics but can facilitate a quick guidance.

# Groupings

## What is a grouping 

Grouping describes multiple sets of column headers. Each set of column headers is refered to as a group. Therefore a grouping contains multiple groups. An example from proteomics: Quantification results of hundreds of proteins (features in rows) in different samples (columns) such as

| Protein      | WT_01      |  WT_01      | KO_01      | KO_02      |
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

## How to annotate columns headers to groups 

## What kind of tests can be performed to compare groups and how?

## 