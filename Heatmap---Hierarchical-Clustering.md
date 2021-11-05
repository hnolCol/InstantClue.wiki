


***

### Data Processing 

#### Hierarchical Clustering

For all metrics and methods expect the _nanEucledian_, Instant Clue filters out all rows that contain any missing value (e.g. NaN). Additionally, all rows that contain the same value (e.g. standard deviation equals zero) are removed from the data.

#### Heatmap  

In a heatmap the ordering in the data remain unchanged (in contrast to a hierarchical clustering). However rows are filtered by the parameter *min.required.valid.values* (defaults to 3) prior to visualisation (more informations in the **Setting Details** below). Please note that if the number of columns used is below 3 no filtering is applied. 

***


### Exporting heat maps to excel



Instant Clue allows to export a heat map to an Excel file. The cells will be coloured according to the value in the heat map. The order of the heat map will be preserved. Usefully the Excel file contains a clusterIndex and a dataIndex column which indicates the order in the heat map and in the data. 




***

### Indicate Groupings In Heatmaps

If you have never heard anything about _Groupings_ please go through [this tutorial](https://github.com/hnolCol/instantclue/wiki/Groupings) and the [FAQs](https://github.com/hnolCol/instantclue/wiki/Frequently-Asked-Questions#groupings). In short, a grouping is a collection of groups. Each group contains column headers that should be considered as a single group such as wild type (WT) or a specific time point.
If you defined some Groupings and you plot a heat map a dialog window is prompted requesting the groupings that should be displayed above the heatmap.
 

### Colormaps in hierarchical clustering


### Defining and exporting detected clusters


### Define clustering metric and method. 


### Dealing with missing values (NaN) 


### Setting Details
