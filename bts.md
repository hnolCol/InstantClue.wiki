# btS Tutorial

Welcome to the btS tutorial page. This page covers the main topics of the btS Seminar. 
InstantClue version 0.12.2 has been used in this tutorial. 
Throughout the seminar, the available tutorial data within the software are used. Instant Clue has been developed in a proteomics laboratory and hence the software has been developed with the 'omics' science in mind. 

## Recording

Once the video is available, a link will be posted here.

## Overview 

The course will cover the following topics. 

**General introduction**

1. Graphical user interface 
2. Load data into Instant Clue
3. Chart types
4. Modifying charts
5. Main Figure
6. Filtering (Categorical, Numerical)

**Advanced plotting and data analysis**
1. Hierarchical clustering. 
2. K-Means clustering.
3. Dimensional reduction (PCA, UMAP)  

### Vocabulary/ Terminology 

* wide data format means that any feature (such as genes, proteins) are in rows and samples are in columns. The cells represent the quantitative value (abundance). For example:

| ID | Gene name | Sample 1 | Sample 2 | ... | -log10 p-value |  log2FC |Significant (FDR < 5%) |
|----|----------|-------|-------|-------|-------|-------|-------|
| 1  | ABC1      | 12.0    |12.3   |... |4.2   |2.2   |+   |
| 2  | ABC2   | 14.2  |14.4  |...    |0.52   |0.2   | - |
| 3  | ABC3   | 16.2 |16.5 |... |2.2   |-1.2   |+   |

* In the long data format, there is a single column for the variable (sample & gene name) and the value (abundance).

| ID | Gene name | Sample | Value |
|----|----------|-------|-------|
| 1  | ABC1      | 1    |12.0    |
| 1  | ABC1   | 2  |12.3  |
| 1  | ABC2   | 1 |14.2 |
| 1  | ABC2      | 2    |14.4   |
| 1  | ABC3   | 1  |16.2  |
| 1  | ABC3   | 2 |16.5 |


### 1. Graphical user interface 
Instant Clues plotting functionality is mostly covered by drag & drop gestures which is triggered by using the column headers and the receiver boxes. Please [be redirected](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface) for an introduction to the graphical user interface. 

The tutorial will cover the graphical user interface in the very beginning. Most data transformation functions are available from the context menu of the column header tree view (left, see Guid introduction). 

#### Quick Select and Live Graph

The Quick Select and Live Graph widgets were introduced to facilitate the visual analytics capabilities in Instant Clue.  
You can read [here](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface#live-graph) about the function. 

### 2. Load data into Instant Clue 

Please find more information about loading txt files and data from Excel [on this page. ](https://github.com/hnolcol/wiki/Load-files)
> The most common pitfall that results in an error is the incorrect setting of the decimal point. This can be modified in the Settings -> Load Data. 

### 3. Chart types 

There are various chart types available that can be used to explore the data. As mentioned before, the data are added to the receiver boxes using drag & drop which will create a new chart. By default, the software will use the previously used one (and throw an error if the data are not suitable). 
Please follow [this link](https://github.com/hnolCol/instantclue/wiki/Plot-Types) (currently working on it) to get more information about chart types. 


### 5. Main Figure

The main figure is a way to ensure that charts are aligned and of constant size independent of the screen resolution. Essentially, the 'main figure' is an A4 page that is not resizable. This page is divided into a grid (rows x columns) and an axis can be placed into the grid. Then the chart from the main figure can be exported to a specific axis. Any alterations done to the chart in the main figure do not affect the chart in the main figure. Please see [this page](https://github.com/hnolCol/instantclue/wiki/Main-Figure) for more information. 

### 6. Filtering (Categorical, String-based, Numerical)
#### Numeric
Filtering is a common procedure in data analysis. Instant Clue offers numeric filtering for Numeric Floats using procedures like 'greater than', 'in-between' or topN selections. [(Filtering)](https://github.com/hnolCol/instantclue/wiki/Filtering)
In addition, there are two distinct filters for categorical/text data. 
### Categorical / Text-based
A category is defined as a fixed term, for example, a GO term ('mitochondria') is considered a categorical. And filtering based on these terms should be exclusively targeting a specific term, for instance, if you subset the data based on the literal string 'mitochondria' then genes annotated with 'mitochondrial inner membrane' would also match the filtering criteria (containing the word 'mitochondria'). Therefore, in Instant Clue these two different types of filtering/matching are called 'Find strings' and 'Categorical Filter'. 


## Advanced Plotting and Analysis

This section covers chart types that involve more complex calculations including hierarchical clustering and dimensional reduction techniques such as principal component analysis (PCA) and UMAP. 
For several statistical tests and to easily interpret the generated charts, it is required to define a grouping that are briefly described below.

### Groupings 


> **Grouping:** A grouping defines a set of columns that belong to a certain group. For example, assume that you have a wide data format (samples in columns) and you have 3 replicates for wild type (WT) and 3 replicates for a knock-out (KO) cell line. Then a grouping defines that the three WT samples and the three KO samples are grouped. This allows the software to compare the two groups (WT vs KO) using statistical tests such as a two-sided t-test. 

The software offers numerous functions to create groups based on the sample names. Instructions are available [here](https://github.com/hnolCol/instantclue/wiki/Groupings) and will be covered in the video.






### 1. Hierarchical clustering 

Hierarchical clustering has been proven extremely useful in unraveling distinct patterns in data, especially in the case of numerous groups (for example Genotype, Treatment, Time). In this section, we explore the data after extracting statistically significant hits. 

For more details, [read here](https://github.com/hnolCol/instantclue/wiki/Heatmap---Hierarchical-Clustering)



### 2. K-Means Clustering

K-means clustering is a popular unsupervised machine learning algorithm used for partitioning a dataset into 'k' clusters. It iteratively assigns data points to the nearest cluster centroid and updates the centroids based on the mean of the points in each cluster. This process continues until the centroids no longer change significantly, converging to a solution where data points are clustered based on similarity. In k-means clustering, similarity is typically measured using the Euclidean distance between data points and cluster centroids. The Euclidean distance is calculated as the square root of the sum of squared differences between the coordinates of two points in space. The point is assigned to the cluster with the nearest centroid, which minimizes the Euclidean distance.

Instant Clue offers a one-click option to calculate and visualize clusters defined by the k-means technique. The number of clusters can be defined in the settings. 

<img width="647" alt="image" src="https://github.com/hnolCol/instantclue/assets/24191910/93a3752c-f218-4b21-a5d4-4e5de0faf1e5">



### 3. Dimensional Reduction (PCA, UMAP) 


Principal Component Analysis (PCA) is a dimensionality reduction technique used to transform high-dimensional data into a lower-dimensional space while preserving most of the important information. It achieves this by identifying the directions (principal components) along which the data varies the most. These components are orthogonal to each other, allowing for the reduction of dimensions while minimizing information loss.


Unified Manifold Approximation and Projection (UMAP) is a nonlinear dimensionality reduction technique used for visualizing and analyzing high-dimensional data in a lower-dimensional space. It preserves **both local and global** structure of the data by modeling the manifold structure. UMAP computes a low-dimensional representation of the data by optimizing the layout of points in the lower-dimensional space to reflect the high-dimensional similarities between data points. It is particularly effective for visualizing complex datasets and capturing nonlinear relationships. Especially the use of UMAP and a density based clustering such as HDBSCAN has been proven to be very powerful in detection of clusters. Nevertheless, both methods are sensitive to changes in the settings (min_dist, n_neighbors) and the position of the data in the manifold as well as the cluster size might not mean anything. If you are interested in testing UMAP please be invited to go through [this blog post](https://pair-code.github.io/understanding-umap/).
 

## Frequently asked questions/ Questions from the seminar 

The following questions occurred during the seminar: 

1. 


